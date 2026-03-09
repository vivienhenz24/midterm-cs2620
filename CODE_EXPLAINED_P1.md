# Pset 1 — Code Explained Line by Line

---

## Table of Contents
1. [rpcgame.capnp](#rpcgamecapnp) — the RPC schema
2. [rpcgame.hh](#rpcgamehh) — shared types and helpers
3. [rpcg-client.cc](#rpcg-clientcc) — client logic
4. [rpcg-server.cc](#rpcg-servercc) — server logic
5. [clientstub.cc](#clientstubcc) — ★ Cap'n Proto client transport (most important)
6. [serverstub.cc](#serverstubcc) — ★ Cap'n Proto server transport (most important)

---

## rpcgame.capnp

This is the **interface definition** — it describes the shape of every RPC call. Cap'n Proto reads this file and generates C++ code (`rpcgame.capnp.h` and `rpcgame.capnp.c++`) so you never write serialization/deserialization by hand.

```capnp
@0xdf89adcbf7e8a061;
```
A unique 64-bit schema ID. Cap'n Proto requires this to identify the schema file.

```capnp
using Cxx = import "/capnp/c++.capnp";
$Cxx.namespace("rpcgame");
```
Tells the C++ code generator to put all generated types inside `namespace rpcgame`.
So in C++ you write `rpcgame::RPCGame::Client`, `rpcgame::TryItem`, etc.

```capnp
struct TryItem {
  serial @0 :UInt64;
  name   @1 :Text;
  count  @2 :UInt64;
}
```
One item inside a batch. Fields:
- `serial` — a monotonically increasing number (1, 2, 3…). Used so the server can process items **in the exact order the client sent them**, even if batches arrive out of order.
- `name` — the name string from the input file.
- `count` — the count number from the input file.
The `@0`, `@1`, `@2` are **field ordinals** — Cap'n Proto uses these (not field names) for wire compatibility.

```capnp
interface RPCGame {
  tryBatch @0 (batch :List(TryItem)) -> (values :List(UInt64));
  done     @1 () -> (clientChecksum :Text, serverChecksum :Text);
}
```
The RPC interface with two methods:
- `tryBatch` — client sends a list of TryItems, server returns a list of uint64 responses (one per item, in the same order).
- `done` — client calls this at the very end. Server returns both checksums so the client can verify correctness.

---

## rpcgame.hh

The shared header included by all four `.cc` files. Declares the function signatures that `clientstub.cc` and `serverstub.cc` must implement, and the function signatures that `rpcg-client.cc` and `rpcg-server.cc` must implement.

```cpp
void client_connect(std::string address);
void client_send_try(const char* name, size_t name_len, uint64_t count);
void client_finish();
```
Implemented in `clientstub.cc`. Called by `rpcg-client.cc`.
- `client_connect` — open the TCP connection to the server.
- `client_send_try` — queue one (name, count) item for sending.
- `client_finish` — flush the last partial batch and wait for all responses.

```cpp
void server_start(std::string address);
```
Implemented in `serverstub.cc`. Called by `rpcg-server.cc`. Starts listening and never returns.

```cpp
void client_recv_try_response(uint64_t value);
```
Implemented in `rpcg-client.cc`. Called by `clientstub.cc` when a response arrives. Updates the server-side checksum hash.

```cpp
uint64_t server_process_try(uint64_t serial, const char* name, size_t name_len, uint64_t count);
```
Implemented in `rpcg-server.cc`. Called by `serverstub.cc` for each item in a batch. Computes and returns the response.

```cpp
std::string client_checksum();
std::string server_checksum();
```
Implemented in BOTH `rpcg-client.cc` and `rpcg-server.cc`. Both sides compute both checksums independently, then compare them via the `done` RPC.

```cpp
inline void XXH3_64bits_update_uint64(XXH3_state_t* ctx, uint64_t value) {
    if constexpr (std::endian::native == std::endian::big) {
        value = std::byteswap(value);
    }
    XXH3_64bits_update(ctx, &value, sizeof(value));
}
```
Helper to hash a uint64 into an XXH3 state. The `if constexpr` check ensures that on big-endian machines the bytes are swapped so the hash is always computed in little-endian order. This guarantees the client and server (which might theoretically run on different machines) get the same hash even if they have different byte orders.

```cpp
inline std::string XXH3_64bits_hexdigest(XXH3_state_t* ctx) {
    uint64_t digest = XXH3_64bits_digest(ctx);
    return std::format("{:016x}", digest);
}
```
Finalizes the hash and returns it as a 16-character hex string. `{:016x}` means: hex, lowercase, zero-padded to 16 digits.

```cpp
template <typename T>
inline T from_str_chars(const std::string& s, int base = 10) { ... }
```
Parses a string into a number (uint64, int, etc.) and throws if the entire string isn't consumed. Used for parsing command-line arguments.

```cpp
#define NONCOPYABLE(class_name) \
    class_name(const class_name&) = delete; \
    class_name(class_name&&) = delete; \
    ...
```
A macro that deletes the copy/move constructors and assignment operators for a class. Used in `rpc_client` and `rpc_server` to prevent accidental copying of objects that own resources.

---

## rpcg-client.cc

The **client application logic**. Reads input, hashes what it sends, hashes responses it receives, and drives the stub functions.

### The `rpc_client` class

```cpp
struct input_line {
    const char* name;
    size_t name_len;
    size_t count;
};
std::vector<input_line> _inputs;
```
Each parsed line from the input file. Note: `name` is a **raw pointer into the mmap'd file** — no string copy needed. This is fast.

```cpp
XXH3_state_t* _ctx[2];
```
Two hash states: index 0 = `client_type` (what we sent), index 1 = `server_type` (what we received back). Both sides compute both of these, then compare.

### Constructor

```cpp
_inputfd = open(filename, O_RDONLY);
off_t sz = lseek(_inputfd, 0, SEEK_END);
_inputdata = mmap(nullptr, _inputlen, PROT_READ, MAP_SHARED, _inputfd, 0);
```
Opens the file, finds its size with `lseek`, then `mmap`s it into memory. `mmap` lets the OS page in parts of the file on demand — much faster than `read()` for large files.

```cpp
const char* s = reinterpret_cast<char*>(_inputdata);
while (s != efile) {
    // scan for name (up to comma)
    // parse count after comma
    _inputs.emplace_back(line, size_t(comma - line), value);
}
```
Parses the file in one pass. For each line, records a pointer to the start of the name (inside the mmap buffer), the name length, and the parsed count.

### `run()`

```cpp
void rpc_client::run(uint64_t n, steady_time_point timestamp) {
    while (i != n) {
        const input_line& line = _inputs[_inputindex];
        ++_inputindex;
        if (_inputindex == _inputs.size()) { _inputindex = 0; }  // wrap around
```
Cycles through the input lines in a ring. If you request more RPCs than lines in the file, it wraps and reuses from the beginning.

```cpp
        XXH3_64bits_update(_ctx[client_type], line.name, line.name_len);
        XXH3_64bits_update_uint64(_ctx[client_type], line.count);
```
Hash the name and count into `client_checksum` **before** sending. Both sides will compute this same hash if they received the same data.

```cpp
        client_send_try(line.name, line.name_len, line.count);
```
Hand off to the stub. This may or may not block depending on the in-flight window.

### `process_response()`

```cpp
void rpc_client::process_response(uint64_t value) {
    XXH3_64bits_update_uint64(_ctx[server_type], value);
}
```
Called by `clientstub.cc` when a response arrives (in order). Hashes the response value into `server_checksum`.

### `main()`

```cpp
rpcc = std::make_unique<rpc_client>(filename);  // parse the file
client_connect(address);                         // open TCP connection
rpcc->run(n, start_time);                       // send n RPCs
client_finish();                                 // flush + verify checksums
```
Linear flow. `client_finish()` internally sends the `done` RPC and prints whether the checksums matched.

---

## rpcg-server.cc

The **server application logic**. Processes each item in order and maintains its own checksums.

### The `rpc_server` class

```cpp
uint64_t _want_serial = 1;
std::mutex _mutex;
std::condition_variable _cv;
```
The server enforces strict ordering. `_want_serial` starts at 1. Each call to `process_try` must wait until its `serial` equals `_want_serial` before it can proceed.

### `process_try()`

```cpp
uint64_t rpc_server::process_try(uint64_t serial, const char* name,
                                  size_t name_len, uint64_t value) {
    std::unique_lock<std::mutex> guard(_mutex);
    _cv.wait(guard, [this, serial]() { return serial == _want_serial; });
    ++_want_serial;
```
Acquires the mutex, then blocks (releasing the mutex while waiting) until it's this item's turn. Once it proceeds, increments `_want_serial` so the next serial can go.

Why is this needed? Because `serverstub.cc` processes batches synchronously (one batch at a time), the serial ordering within a single batch is already guaranteed. But the mutex/condvar exist as a safety net in case of any concurrency.

```cpp
    XXH3_64bits_update(_ctx[client_type], name, name_len);
    XXH3_64bits_update_uint64(_ctx[client_type], value);
```
The server also hashes what it received — this builds the server's copy of `client_checksum`. At the end both sides compare; if anything was dropped/reordered, the hashes won't match.

```cpp
    uint64_t response = XXH3_64bits(name, name_len) + value + _count;
    ++_count;
```
The actual computation. Response = hash of name + value + how many items have been processed so far. `_count` makes every response unique even if the same (name, value) pair is sent twice. This is why order matters: if item #5 is processed before item #4, `_count` will be different and the response will be wrong.

```cpp
    XXH3_64bits_update_uint64(_ctx[server_type], response);
    guard.unlock();
    _cv.notify_all();
    return response;
```
Hash the response into `server_checksum`, release the lock, wake up any waiting threads, return the response.

---

## clientstub.cc

★ **Most important file.** Implements the Cap'n Proto RPC transport for the client. This is where all the batching, windowing, and async logic lives.

### Constants

```cpp
static constexpr size_t kBatchSize = 1024;
static constexpr size_t kMaxInFlight = 80;
static constexpr size_t kResumeInFlight = 72;
```
- `kBatchSize = 1024` — collect 1024 items before sending one RPC. This is the single biggest performance win: instead of 1 RPC per item (expensive), we do 1 RPC per 1024 items.
- `kMaxInFlight = 80` — max number of batches sent but not yet acknowledged by the server. Keeping many in-flight keeps the network pipe full.
- `kResumeInFlight = 72` — when we hit 80 in-flight, drain completions until we're back to 72 before sending more. The gap of 8 reduces the "stop-start" pattern.

### Class members

```cpp
std::unique_ptr<capnp::EzRpcClient> _client;
rpcgame::RPCGame::Client _rpc;
kj::TaskSet _tasks;
```
- `_client` — the Cap'n Proto RPC connection to the server.
- `_rpc` — the proxy object you call RPC methods on. When you call `_rpc.tryBatchRequest()`, it creates an outgoing RPC message.
- `_tasks` — a KJ task set. It holds pending async promises. When a promise resolves, its callback runs.

```cpp
uint64_t _next_send_serial = 1;
std::vector<TryItem> _pending_batch;
size_t _in_flight_count = 0;
size_t _completed_tokens = 0;
kj::Own<kj::PromiseFulfiller<void>> _completion_fulfiller;
bool _async_failed = false;
```
- `_next_send_serial` — the serial number to assign to the next item. Starts at 1, increments by 1 per item.
- `_pending_batch` — items waiting to be included in the next batch RPC. Grows until it hits `kBatchSize`, then gets flushed.
- `_in_flight_count` — how many batch RPCs are currently awaiting a response.
- `_completed_tokens` — how many completions have arrived but haven't been "consumed" yet by the main thread.
- `_completion_fulfiller` — if the main thread is blocked waiting for a completion, this is used to wake it up.

### `send_try()`

```cpp
void send_try(const char* name, size_t name_len, uint64_t count) {
    _pending_batch.push_back(
        TryItem{_next_send_serial++, std::string(name, name_len), count});
    if (_pending_batch.size() >= kBatchSize) {
        flush_pending_batch();
    }
}
```
Called for each item by `rpcg-client.cc`. Appends the item (with its serial number) to `_pending_batch`. Once the batch hits 1024 items, flush it.

### `flush_pending_batch()` — the core of the client

```cpp
void flush_pending_batch() {
    if (_pending_batch.empty()) { return; }
```
Nothing to do if the batch is empty.

```cpp
    auto request = _rpc.tryBatchRequest();
    auto batch = request.initBatch(_pending_batch.size());
    for (size_t i = 0; i != _pending_batch.size(); ++i) {
        auto entry = batch[i];
        entry.setSerial(_pending_batch[i].serial);
        entry.setName(_pending_batch[i].name);
        entry.setCount(_pending_batch[i].count);
    }
```
Build the Cap'n Proto request message. `initBatch(n)` allocates space for n TryItems in the message. Then we fill in each one. This is zero-copy — the entries are written directly into the Cap'n Proto buffer that will be sent on the wire.

```cpp
    auto promise = request.send()
        .then([this](capnp::Response<rpcgame::RPCGame::TryBatchResults>&& response) {
            auto values = response.getValues();
            for (auto value : values) {
                client_recv_try_response(value);  // hash each response in order
            }
            --_in_flight_count;
            ++_completed_tokens;
            if (_completion_fulfiller.get() != nullptr) {
                _completion_fulfiller->fulfill();
                _completion_fulfiller = nullptr;
            }
        });
```
`request.send()` — fires the RPC and immediately returns a **KJ promise**. A promise is a handle to a result that doesn't exist yet.

`.then(...)` — attaches a callback. When the server responds, this lambda runs:
1. Iterates through all the response values and calls `client_recv_try_response(value)` for each — this hashes each response into `server_checksum`.
2. Decrements `_in_flight_count` — one batch has landed.
3. Increments `_completed_tokens` — signals that a completion is available.
4. If the main thread is sleeping on `_completion_fulfiller`, wakes it up.

```cpp
    ++_in_flight_count;
    _tasks.add(kj::mv(promise));
    _pending_batch.clear();
```
Increment in-flight count, register the promise with the task set (so it gets driven by the event loop), clear the batch so it can be refilled.

```cpp
    if (_in_flight_count >= kMaxInFlight) {
        drain_to_resume_watermark();
    }
```
If we've hit 80 in-flight, stop sending and drain until we're back to 72.

### `drain_to_resume_watermark()` and `wait_for_one_completion()`

```cpp
void drain_to_resume_watermark() {
    while (_in_flight_count > kResumeInFlight) {
        wait_for_one_completion();
    }
}
```
Keep waiting for completions until in-flight drops to 72.

```cpp
void wait_for_one_completion() {
    if (_async_failed) { fail_async(); }

    if (_completed_tokens != 0) {
        --_completed_tokens;
        return;  // fast path: a completion already arrived
    }
```
Fast path: if a completion already came in (callback ran and incremented `_completed_tokens`), consume it immediately without blocking.

```cpp
    auto paf = kj::newPromiseAndFulfiller<void>();
    auto promise = kj::mv(paf.promise);
    _completion_fulfiller = kj::mv(paf.fulfiller);
    promise.wait(_client->getWaitScope());
```
Slow path: create a promise+fulfiller pair. Store the fulfiller so the completion callback can call `fulfill()` on it. Then call `promise.wait()` — this **runs the Cap'n Proto event loop** until the fulfiller is triggered.
This is the only place the main thread ever truly blocks.

```cpp
    if (_async_failed) { fail_async(); }
    --_completed_tokens;
```
After waking up, check for errors (the `taskFailed` callback sets `_async_failed`). Then consume the token.

### `taskFailed()` — error handling

```cpp
void taskFailed(kj::Exception&& exception) override {
    _async_failed = true;
    _async_error = exception.getDescription().cStr();
    if (_completion_fulfiller.get() != nullptr) {
        _completion_fulfiller->fulfill();
        _completion_fulfiller = nullptr;
    }
}
```
If any async RPC fails (network error, server crash, etc.), this is called. Sets the error flag, and wakes up the sleeping main thread if it's waiting. The main thread then sees `_async_failed` and calls `fail_async()` which prints the error and exits.

### `finish()`

```cpp
void finish() {
    flush_pending_batch();                      // send the last partial batch
    while (_in_flight_count != 0) {            // wait for ALL in-flight batches
        wait_for_one_completion();
    }

    auto done_req = _rpc.doneRequest();
    auto done_resp = done_req.send().wait(_client->getWaitScope());
```
After all items are sent, flush the last partial batch (which may have fewer than 1024 items), drain all remaining in-flight batches, then send the `done` RPC synchronously and wait for the response.

```cpp
    std::string remote_client_checksum = done_resp.getClientChecksum().cStr();
    std::string remote_server_checksum = done_resp.getServerChecksum().cStr();
    std::string my_client_checksum = client_checksum();
    std::string my_server_checksum = server_checksum();
    bool ok = my_client_checksum == remote_client_checksum
           && my_server_checksum == remote_server_checksum;
    std::cout << ...;
```
Compares both checksums. If they match, everything was correct. Prints the result.

---

## serverstub.cc

★ **Most important file (server side).** Implements the Cap'n Proto RPC server. Much simpler than the client because it's purely reactive — it just responds to incoming RPCs.

### `RPCGameImpl` class

```cpp
class RPCGameImpl final : public rpcgame::RPCGame::Server {
```
Inherits from the Cap'n Proto generated base class `RPCGame::Server`. You override virtual methods for each RPC.

### `tryBatch()`

```cpp
kj::Promise<void> tryBatch(TryBatchContext context) override {
    auto params = context.getParams();
    auto batch = params.getBatch();
```
`context` contains both the incoming request (`getParams()`) and the place to put the response (`getResults()`). `getBatch()` returns the list of TryItems from the wire — zero-copy, you're reading directly from the received Cap'n Proto buffer.

```cpp
    auto values = context.getResults().initValues(batch.size());
    for (uint i = 0; i < batch.size(); ++i) {
        auto item = batch[i];
        auto name = item.getName();
        uint64_t result = server_process_try(item.getSerial(),
                                             name.cStr(),
                                             name.size(),
                                             item.getCount());
        values.set(i, result);
    }
```
Allocates the response list (same size as the batch), then loops through each item, calls `server_process_try()` (which handles ordering and hashing in `rpcg-server.cc`), and writes the result into the response. The responses are written in the same order as the inputs.

```cpp
    return kj::READY_NOW;
```
The RPC is complete synchronously. Cap'n Proto will send the response back to the client.

### `done()`

```cpp
kj::Promise<void> done(DoneContext context) override {
    auto results = context.getResults();
    results.setClientChecksum(client_checksum());
    results.setServerChecksum(server_checksum());
```
Fills in both checksums from `rpcg-server.cc`. These are what the client compares against its own checksums.

```cpp
    if (!_shutdown_started.exchange(true)) {
        std::thread shutdown_thread([] {
            using namespace std::chrono_literals;
            std::this_thread::sleep_for(100ms);
            std::exit(0);
        });
        shutdown_thread.detach();
    }
    return kj::READY_NOW;
}
```
The `_shutdown_started.exchange(true)` is atomic: returns the old value and sets it to true in one operation. So only the first call to `done` starts the shutdown thread. The thread waits 100ms (to give the response time to be sent over the wire) then exits the process. `detach()` means we don't wait for the thread — fire and forget.

### `server_start()`

```cpp
void server_start(std::string address) {
    auto [host, port] = split_host_port(address);
    std::string bind_address = host + ":" + std::to_string(port);

    capnp::EzRpcServer server(kj::heap<RPCGameImpl>(), bind_address);

    std::cout << "Server listening on " << address << "\n";
    kj::NEVER_DONE.wait(server.getWaitScope());
}
```
`kj::heap<RPCGameImpl>()` creates the handler object on the heap (Cap'n Proto manages its lifetime).
`EzRpcServer` binds to the address and starts accepting connections.
`kj::NEVER_DONE.wait(...)` runs the event loop **forever** — this is how the server stays alive. It never returns, which is why the declaration says "does not return."

---

## How the checksum verification works end-to-end

```
Client sends:           item1(serial=1, name="foo", count=5)
                        item2(serial=2, name="bar", count=3)
                        ...

Client hashes (ctx[0]): hash(name1, count1), hash(name2, count2), ...  → client_checksum
Server also hashes:     hash(name1, count1), hash(name2, count2), ...  → client_checksum (must match)

Server responds:        response1, response2, ...
Server hashes (ctx[1]): hash(response1), hash(response2), ...          → server_checksum
Client also hashes:     hash(response1), hash(response2), ...          → server_checksum (must match)

At the end:
  client sends done RPC
  server replies with its client_checksum and server_checksum
  client compares: if all 4 values match → "match: true"
```

If any item was **dropped**, **duplicated**, or delivered **out of order**, the checksums won't match. That's why the serial number + the condvar ordering in `rpcg-server.cc` is critical.
