# Pset 1 — Every Commit Explained

---

## Commit 1 — `117d96b` → 18,260 RPC/s
**"rfc: use grpc async api to make async client"**

**The problem with the handout code:**
The original `send_try()` called `_stub->Try(...)` which is **synchronous** — it sent one RPC and then *sat and waited* for the response before returning. So the client was doing: send → wait → send → wait → ... one at a time. Like waiting for every email reply before writing the next email.

**What changed:**

Added the `AsyncCall` struct to hold the lifetime of one in-flight RPC:
```cpp
struct AsyncCall {
    TryResponse response;
    grpc::ClientContext context;
    grpc::Status status;
    std::unique_ptr<grpc::ClientAsyncResponseReader<TryResponse>> rpc;
    bool done = false;
};
```
Previously, these were stack-allocated local variables inside `send_try()` — they'd get destroyed when the function returned, which is why you couldn't have multiple in-flight: gRPC still needs those objects alive until the response arrives. Moving them to the heap (via `new AsyncCall`) lets them outlive `send_try()`.

`send_try()` now launches the RPC without waiting:
```cpp
auto* call = new AsyncCall;
call->rpc = _stub->AsyncTry(&call->context, request, &_cq);
call->rpc->Finish(&call->response, &call->status, call);  // `call` is the tag
_calls.push_back(call);
++_in_flight;
```
`AsyncTry` fires the RPC and returns immediately. The response will arrive in the `CompletionQueue _cq` later.
Passing `call` as the tag means when gRPC notifies us of completion, we get the pointer back and know exactly which call finished.

`drain_one()` is the new function that waits for **one** completion:
```cpp
_cq.Next(&tag, &ok);            // blocks until one RPC finishes
auto* call = static_cast<AsyncCall*>(tag);
call->done = true;
--_in_flight;
// deliver all consecutive completed calls from the front
while (!_calls.empty() && _calls.front()->done) {
    auto* c = _calls.front(); _calls.pop_front();
    client_recv_try_response(from_str_chars<uint64_t>(c->response.value()));
    delete c;
}
```
The in-order delivery is already handled here: we only deliver from the **front** of `_calls` while they are `done`. If response #3 arrives before #2, we mark #3 done but don't deliver it until #2 arrives.

`send_try()` only calls `drain_one()` when `_in_flight >= _max_window` (100). So it sends up to 100 RPCs without waiting, then drains one to free a slot.

**Result: 18,260 RPC/s** (was ~6,400 in handout sync code, 4x improvement)

---

## Commit 2 — `9d1ac30` → 20,043 RPC/s
**"rfc: rmv gzip"**

**What changed:**
Removed GZIP compression from both client and server:

Client (`client_connect`):
```cpp
// REMOVED:
grpc::ChannelArguments args;
args.SetCompressionAlgorithm(GRPC_COMPRESS_GZIP);
// NOW:
grpc::CreateChannel(address, grpc::InsecureChannelCredentials())
```

Server (`server_start`):
```cpp
// REMOVED:
builder.SetDefaultCompressionAlgorithm(GRPC_COMPRESS_GZIP);
```

**Why this helps:** Compression exists to reduce network bytes. But on `localhost`, there's no real network — the "network" is just shared memory in the kernel. Compressing and decompressing burns CPU for zero benefit. Removing it saves ~10% CPU.

**Result: 20,043 RPC/s**

---

## Commit 3 — `fd5b403` → 21,073 RPC/s
**"rfc: rmv health check and reflection"**

**What changed (server only):**
```cpp
// REMOVED from server_start():
grpc::EnableDefaultHealthCheckService(true);
grpc::reflection::InitProtoReflectionServerBuilderPlugin();
// and the two includes
```

**Why:** gRPC's health check service lets external tools ping the server to ask "are you alive?" and the reflection plugin lets clients discover the server's API schema at runtime. Both are useful for production services but pure overhead for this benchmark. Removing them means less code running on every connection.

**Result: 21,073 RPC/s**

---

## Commit 4 — `6c56f04` → 28,263 RPC/s
**"rfc: change window to 16"**

**What changed:**
```cpp
// Before:
static constexpr uint64_t _max_window = 100;
// After:
static constexpr uint64_t _max_window = 16;
```

One line. Window went from 100 down to 16 and performance went **up** significantly (~35% jump).

**Why smaller window = faster here:**
This is counterintuitive. The key insight is that `drain_one()` uses `_cq.Next()` which is **blocking** — when it blocks, it also processes *all* ready events including out-of-order delivery. A window of 100 means you build up a lot of queue pressure before draining. A window of 16 means you drain more frequently, but each drain call is faster and the deque stays short (less time searching for the front's completion). On localhost where RTT is near-zero, a smaller window keeps the pipeline more responsive.

**Result: 28,263 RPC/s**

---

## Commit 5 — `07239f5` → 6,478 RPC/s
**"Reset to 90293e6 while keeping NOTEBOOK.md"**

**What happened:** You deliberately reset back to the **handout code** (the original sync gRPC version). You felt you'd been using AI too much and wanted to rewrite everything from scratch to actually understand it. The reset restored the old synchronous stub, gzip compression, health check, etc.

The only thing kept: `NOTEBOOK.md` with the history of your experiments.

**Result: 6,478 RPC/s** — expected, it's the baseline sync code again.

---

## Commit 6 — `9efbde8` → 8,680 RPC/s
**"replace try stub with async api"**

This is the **second clean rewrite** of the client, starting from the handout code. You did it yourself this time.

**What changed:**
Replaced the synchronous `_stub->Try(...)` with the async API, but still waiting immediately after each call (no windowing yet). The key pieces:

```cpp
// NEW: persistent completion queue
grpc::CompletionQueue _cq;
```

In `send_try()`:
```cpp
std::unique_ptr<grpc::ClientAsyncResponseReader<TryResponse>> rpc(
    _stub->PrepareAsyncTry(&context, request, &_cq));
rpc->StartCall();
rpc->Finish(&response, &status, (void*)1);  // fire the RPC

void* tag; bool ok = false;
_cq.Next(&tag, &ok);  // immediately wait for it
```

You're still waiting for every single response before continuing (`_cq.Next()` right after `Finish()`), so there's still no parallelism. But you removed gzip from the start, so the speedup comes entirely from no compression.

Also: you used `(void*)1` as the completion tag instead of a pointer. That's fine when you're only ever waiting for one RPC at a time (you know what just completed), but won't work once you have multiple in-flight.

**Result: 8,680 RPC/s** (vs 6,478 — improvement just from no gzip)

---

## Commit 7 — `21422c2` → 8,559 RPC/s
**"trycall struct"**

**What changed:**
Moved the RPC state off the stack and into a heap-allocated `TryCall` struct, in preparation for windowing:

```cpp
struct TryCall {
    grpc::ClientContext context;
    TryRequest request;
    TryResponse response;
    grpc::Status status;
    std::unique_ptr<grpc::ClientAsyncResponseReader<TryResponse>> rpc;
};
```

```cpp
auto* call = new TryCall;
call->request.set_serial(...);
call->rpc = _stub->PrepareAsyncTry(&call->context, call->request, &_cq);
call->rpc->StartCall();
call->rpc->Finish(&call->response, &call->status, call);  // `call` is the tag now

void* tag; bool ok = false;
_cq.Next(&tag, &ok);
auto* completed_call = static_cast<TryCall*>(tag);  // cast tag back to struct
```

Two key improvements over commit 6:
1. Tag is now the `call` pointer itself (not `(void*)1`), so you can identify *which* call finished — necessary for windowing.
2. All state lives in `TryCall` on the heap, so it survives past the end of `send_try()`.

Still waiting immediately after each call though — no windowing yet. So performance is roughly the same.

**Result: 8,559 RPC/s** (slightly *worse* due to `new`/`delete` overhead, but now the structure is ready for windowing)

---

## Commit 8 — `bdd2d63` → 31,715 RPC/s
**"poll completion queue and implement counter"**

**The big windowing commit.** This is where parallelism actually happens.

**What changed:**

`send_try()` no longer waits — it just fires and increments a counter:
```cpp
call->rpc->Finish(&call->response, &call->status, call);
++_in_flight;                        // track how many are out there
if (_in_flight >= kMaxInFlight) {   // kMaxInFlight = 32
    poll_one_completion();           // only block when window is full
}
```

`poll_one_completion()` is the new drain function:
```cpp
void poll_one_completion() {
    void* tag; bool ok = false;
    _cq.Next(&tag, &ok);             // wait for one RPC to finish
    auto* call = static_cast<TryCall*>(tag);
    --_in_flight;
    uint64_t value = from_str_chars<uint64_t>(call->response.value());
    client_recv_try_response(value);
    delete call;
}
```

`finish()` drains everything at the end:
```cpp
while (_in_flight > 0) {
    poll_one_completion();
}
```

Now up to 32 RPCs can be in-flight simultaneously. The client sends 32 before ever waiting for a response.

**BUT: checksums broke.** When multiple RPCs are in-flight, the responses can arrive in any order. `client_recv_try_response()` is called in arrival order, not send order. Since the server's responses depend on `_count` (which increments per item in order), the hashes won't match if they're delivered out of order.

**Result: 31,715 RPC/s** (but broken — checksums don't match)

---

## Commit 9 — `98cedf0` → 30,507 RPC/s
**"matching checksums"**

**Fixed the out-of-order delivery problem.**

**What changed:**

Added `serial` field to `TryCall` and changed from one `_serial` counter to two:
```cpp
struct TryCall {
    uint64_t serial = 0;   // NEW
    ...
};
// NEW:
uint64_t _next_send_serial = 1;   // serial to assign to outgoing RPCs
uint64_t _next_deliver_serial = 1; // serial we're waiting to deliver next
```

Added a map to buffer out-of-order completions:
```cpp
std::unordered_map<uint64_t, uint64_t> _completed_by_serial;
```

In `poll_one_completion()`, instead of calling `client_recv_try_response()` immediately:
```cpp
uint64_t value = from_str_chars<uint64_t>(call->response.value());
_completed_by_serial.emplace(call->serial, value);  // buffer it
delete call;
deliver_ready_in_order();  // try to flush in-order
```

`deliver_ready_in_order()` delivers everything that's ready in sequence:
```cpp
void deliver_ready_in_order() {
    while (true) {
        auto it = _completed_by_serial.find(_next_deliver_serial);
        if (it == _completed_by_serial.end()) break;  // not ready yet
        client_recv_try_response(it->second);
        _completed_by_serial.erase(it);
        ++_next_deliver_serial;
    }
}
```

Example: responses 3, 1, 5 arrive in that order:
- 3 arrives → stored in map `{3: v3}`. Next expected is 1. Nothing delivered.
- 1 arrives → stored, map is `{3: v3, 1: v1}`. Next expected is 1. Deliver 1, then 3 (consecutive). Map empty. Next expected = 4.
- 5 arrives → stored. Next expected is 4. Nothing delivered until 4 arrives.

Checksums now match. Slight performance drop vs commit 8 because of the map overhead.

**Result: 30,507 RPC/s**

---

## Commit 10 — `d6cf1aa` → 1,113,427 RPC/s
**"Andreas? more like Alan Turing"**

**The biggest performance jump in the whole pset. Batching.**

Instead of 1 RPC per item, collect 1024 items and send them all in a single RPC.

**Client changes:**

New batch buffer:
```cpp
using TryItem = std::tuple<uint64_t, std::string, uint64_t>;
std::vector<TryItem> _pending_batch;
_pending_batch.reserve(kBatchSize);  // kBatchSize = 1024
```

`send_try()` now just appends to the buffer:
```cpp
_pending_batch.emplace_back(_next_send_serial++, std::string(name, name_len), count);
if (_pending_batch.size() >= kBatchSize) {
    flush_pending_batch();
}
```

`flush_pending_batch()` sends one RPC for the whole batch:
```cpp
auto future = _client.async_call("try_batch_req", _pending_batch);
_in_flight.push_back(std::move(future));
_pending_batch.clear();
```

`poll_one_completion()` receives a whole vector of responses:
```cpp
std::vector<uint64_t> values = _in_flight.front().get().as<std::vector<uint64_t>>();
_in_flight.pop_front();
for (uint64_t value : values) {
    client_recv_try_response(value);  // deliver all 1024 responses
}
```

**Server changes (`serverstub.cc`):**

New handler for `"try_batch_req"`:
```cpp
server->bind("try_batch_req", [](const std::vector<std::tuple<...>>& batch) {
    std::vector<uint64_t> responses;
    for (const auto& [serial, name, count] : batch) {
        responses.push_back(server_process_try(serial, name.data(), name.size(), count));
    }
    return responses;
});
```

**Schema change (`rpcgame.proto`):**
Added `TryBatchRequest` and `TryBatchResponse` message types, and a `TryBatch` RPC method.

**Why 33x faster:** Every RPC has per-call overhead — kernel syscalls, TCP segments, gRPC framing, serialization headers. By batching 1024 items, you pay that overhead once instead of 1024 times. The items themselves take roughly the same time to process, but the transport cost collapses.

This was also still using **rpclib** (not gRPC at this point — you had switched away from gRPC in a prior reset).

**Result: 1,113,427 RPC/s** (33x jump from commit 9)

---

## Commit 11 — `930add1` → 1,492,425 RPC/s
**"capnproto implementation"**

**Switched the entire RPC library from rpclib → Cap'n Proto.**

**`CMakeLists.txt`:** Removed rpclib dependency, added Cap'n Proto + KJ libraries:
```cmake
find_library(CAPNP_RPC_LIBRARY capnp-rpc ...)
find_library(CAPNP_LIBRARY capnp ...)
find_library(KJ_ASYNC_LIBRARY kj-async ...)
find_library(KJ_LIBRARY kj ...)
```
Also added `rpcgame.capnp.c++` to both executables as a source file (the generated Cap'n Proto C++ bindings).

**New schema (`rpcgame.capnp`)** replacing `rpcgame.proto`:
```capnp
struct TryItem { serial @0 :UInt64; name @1 :Text; count @2 :UInt64; }
interface RPCGame {
  tryBatch @0 (batch :List(TryItem)) -> (values :List(UInt64));
  done     @1 () -> (clientChecksum :Text, serverChecksum :Text);
}
```

**`clientstub.cc`:**
- `rpc::client _client` → `capnp::EzRpcClient _client` + `rpcgame::RPCGame::Client _rpc`
- `_client.async_call(...)` → `_rpc.tryBatchRequest()` + Cap'n Proto message builder
- `std::future<...>` in-flight queue → `capnp::RemotePromise<...>` queue
- `flush_pending_batch()` now builds a Cap'n Proto message and calls `request.send()` which returns a promise
- `poll_one_completion()` calls `promise.wait(_client->getWaitScope())` to resolve it

**`serverstub.cc`:**
Completely replaced. `RPCGameServiceImpl` (gRPC class) → `RPCGameImpl` (Cap'n Proto class):
```cpp
class RPCGameImpl final : public rpcgame::RPCGame::Server {
    kj::Promise<void> tryBatch(TryBatchContext context) override { ... }
    kj::Promise<void> done(DoneContext context) override { ... }
};
```
`server->run()` → `kj::NEVER_DONE.wait(server.getWaitScope())`

**Why faster:** Cap'n Proto uses zero-copy encoding — the in-memory layout of objects is the same as the wire format. No serialization/deserialization step. You just write directly into a buffer that gets sent. On localhost where all data stays in memory, this is a significant win.

**Result: 1,492,425 RPC/s**

---

## Commit 12 — `108cc9a` → 2,523,967 RPC/s
**"feat: add expl + o3"**

This commit is only a `NOTEBOOK.md` update — the performance jump came from rebuilding with the `-O3` (or `-Ofast`) compiler flag, which was already configured in `build-o3fast` / `build-ofast` build directories.

`-O3` enables:
- Aggressive inlining (eliminates function call overhead)
- Loop unrolling
- Auto-vectorization (SIMD instructions)
- Better register allocation

No code changes. Just a 70% performance boost from the compiler working harder.

**Result: 2,523,967 RPC/s**

---

## Commit 13 — `d2c53f2` → 2,630,013 RPC/s
**"ai sweep"**

Final tuning commit. Two things changed in `clientstub.cc`:

**1. Window constants tuned from 64 → 80/72:**
```cpp
// Before:
static constexpr size_t kMaxInFlight = 64;
// After:
static constexpr size_t kMaxInFlight = 80;
static constexpr size_t kResumeInFlight = 72;
```

Added `drain_to_resume_watermark()` — instead of draining exactly one completion when the cap is hit, drain **until in-flight drops to 72**:
```cpp
void drain_to_resume_watermark() {
    while (_in_flight_count > kResumeInFlight) {
        wait_for_one_completion();
    }
}
```
This eliminates the stop-start pattern where you'd hit 64, drain 1, immediately hit 64 again, drain 1, etc. Now you drain 8 slots at once, giving you a runway of 8 free slots before you need to drain again.

**2. Better async error handling:**
```cpp
// taskFailed now stores the error and wakes up the blocked thread:
void taskFailed(kj::Exception&& exception) override {
    _async_failed = true;
    _async_error = exception.getDescription().cStr();
    if (_completion_fulfiller.get() != nullptr) {
        _completion_fulfiller->fulfill();
        _completion_fulfiller = nullptr;
    }
}
```
Before, `taskFailed` called `exit(1)` directly which is messy. Now it signals the error through the normal completion path, and `wait_for_one_completion()` checks `_async_failed` after waking up. Added `fail_async()` as a clean exit point.

Also added `_async_failed` checks at the start and end of `wait_for_one_completion()` so errors are caught promptly even if they happened asynchronously.

**Result: 2,630,013 RPC/s** — final performance

---

## Summary Table

| Commit | Change | RPC/s |
|---|---|---|
| handout | Sync gRPC, 1 RPC/item | ~6,400 |
| `117d96b` | Async gRPC, window=100 | 18,260 |
| `9d1ac30` | Remove gzip | 20,043 |
| `fd5b403` | Remove health check/reflection | 21,073 |
| `6c56f04` | Shrink window to 16 | 28,263 |
| `07239f5` | **RESET** back to handout | 6,478 |
| `9efbde8` | Async gRPC (rewrite), no gzip | 8,680 |
| `21422c2` | TryCall struct (prep for window) | 8,559 |
| `bdd2d63` | Window=32 (checksums broken) | 31,715 |
| `98cedf0` | Fix ordering with serial map | 30,507 |
| `d6cf1aa` | **Batching 1024/RPC** (rpclib) | 1,113,427 |
| `930add1` | **Switch to Cap'n Proto** | 1,492,425 |
| `108cc9a` | **-O3 compiler flag** | 2,523,967 |
| `d2c53f2` | Tune window 80/72, error handling | 2,630,013 |
