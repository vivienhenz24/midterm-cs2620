# Pset 2 — Code Explained Line by Line

---

## Table of Contents
1. [Big picture](#big-picture)
2. [utils.hh](#utilshh) — shared helpers
3. [ctconsensus_msgs.hh](#ctconsensus_msgshh) — message types
4. [cotamer.hh](#cotamerhh) — coroutine/event library (public interface)
5. [detail/event_handle.hh](#detailevent_handlehh) — smart pointer for events
6. [detail/cotamer_impl.hh](#detailcotamer_implhh) — coroutine machinery internals
7. [netsim.hh](#netsimhh) — network simulator
8. [ping.cc](#pingcc) — simple demo showing how cotamer + netsim work
9. [ctconsensus.cc](#ctconsensusc) — ★ the Chandra-Toueg consensus algorithm
10. [ctstubborn.cc](#ctstubborncc) — ★ the "stubborn" variant

---

## Big Picture

The pset simulates a **distributed consensus** problem entirely in memory on one machine. There's no real network, no real threads for the servers — everything runs inside a single-threaded **simulated event loop** (`cotamer::driver`).

```
┌─────────────────────────────────────────────────────┐
│                     main()                          │
│  creates N servers + Nancy, all as coroutines       │
│  calls cot::loop() → runs the simulated event loop  │
└─────────────────────────────────────────────────────┘
         ↓ cotamer event loop drives all of:
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐
│ server 0 │  │ server 1 │  │ server 2 │  │ Nancy  │
│consensus │  │consensus │  │consensus │  │        │
└──────────┘  └──────────┘  └──────────┘  └────────┘
       all communicate via netsim channels/ports
```

The "time" is simulated — the clock only advances when the event loop is idle, jumping to the next scheduled timer. This lets 15 minutes of simulated network delays run in milliseconds of real time.

---

## utils.hh

```cpp
template <typename T>
inline T from_str_chars(const std::string& s, int base = 10) { ... }
```
Parses an entire string into a number, throws `std::invalid_argument` if it fails. Used for command-line argument parsing.

```cpp
template <typename RNG>
inline RNG randomly_seeded() {
    std::random_device device;
    std::array<unsigned, RNG::state_size> seed_data;
    for (unsigned i = 0; i != RNG::state_size; ++i) {
        seed_data[i] = device();
    }
    std::seed_seq seq(seed_data.begin(), seed_data.end());
    return RNG(seq);
}
```
Creates a random number generator seeded from `std::random_device` (true entropy source). `RNG::state_size` is a property of Mersenne Twister (`mt19937_64`) — it needs 312 seed words for full entropy. Using a `seed_seq` fills all of them, not just one.

```cpp
std::string short_options_for(const struct option* longopts);
```
Converts a `getopt_long` options table into the short options string for `getopt`. Defined in `detail/utils.cc`.

---

## ctconsensus_msgs.hh

Defines the 4 message types used in the Chandra-Toueg protocol.

```cpp
enum message_type {
    m_prepare, m_propose, m_ack, m_decide
};
```
The 4 kinds of messages, in protocol order.

```cpp
struct message {
    message_type type;
    uint64_t round;       // which round this message belongs to (all but m_decide)
    std::string color;    // the proposed color (all but m_ack)
    uint64_t color_round; // the round in which this color was last adopted (only m_prepare)
    bool ack;             // whether this server accepted the proposal (only m_ack)
};
```
One struct for all 4 message types. Not every field is used by every type — the comment says which.

```cpp
inline message prepare_message(uint64_t round, std::string color, uint64_t color_round) {
    return message{m_prepare, round, color, color_round, false};
}
inline message propose_message(uint64_t round, std::string color) { ... }
inline message ack_message(uint64_t round, bool ack) { ... }
inline message decide_message(std::string color) { ... }
```
Convenience constructors. Makes it hard to accidentally put the wrong field in the wrong place.

---

## cotamer.hh

The public interface of **Cotamer** — the coroutine/async library that powers the simulated event loop. Think of it as a tiny version of Python's `asyncio` or JavaScript's Promise system, but for C++20 coroutines.

### `event`

```cpp
class event {
public:
    inline event();               // creates a new untriggered event
    explicit inline event(nullptr_t); // creates an already-triggered event

    inline void trigger();        // fire the event; wakes up all awaiters
    inline bool triggered() const noexcept;
    inline bool empty() const noexcept;  // triggered OR has no listeners
    inline bool idle() const noexcept;   // has no listeners
};
```

An `event` is a **one-shot signal**. It starts untriggered. Once `trigger()` is called, every coroutine that did `co_await event` wakes up, and future `co_await`s on it return immediately (it stays triggered forever).

Events are **reference-counted** — copying an event shares the same underlying signal. This is why you can pass events around freely.

**Key usage pattern in ctconsensus:**
```cpp
cot::event stopper;
// ... later ...
stopper = cot::after(10s);  // stopper will fire after 10 simulated seconds
while (!stopper.triggered()) {
    auto m = co_await cot::attempt(my_port.receive(), stopper);
    if (!m) break;  // stopper fired
    // process message
}
```

### `task<T>`

```cpp
template <typename T = void>
class task {
public:
    void detach();      // run to completion independently, discard result
    event completion(); // get an event that fires when this task finishes
    void start();       // used for lazy tasks; start execution now
    task_awaiter<T> operator co_await() const noexcept;
};
```

A `task<T>` is a **coroutine that produces a value of type T**. When you call a function that returns `task<T>`, it starts running immediately (eager). To get the result, you `co_await` it, which suspends the caller until the task finishes.

```cpp
// Example:
cot::task<message> server::receive(message_type mt) {  // returns a task
    auto m = co_await my_port_.receive();  // suspend until a message arrives
    co_return m;                           // done, return the message
}

// Caller:
auto m = co_await receive(m_prepare);  // suspend until receive() finishes
```

`detach()` means "run this and I don't care about the result":
```cpp
servers.back().consensus().detach();  // start running, I won't await it
```

### `co_await` keywords

```cpp
struct interest {};       // suspend until someone awaits this task
struct interest_event {}; // get the interest event without suspending
```
These are advanced features for lazy tasks. Not used in ctconsensus directly.

### Event combinators

```cpp
template <typename... Es> inline event any(Es&&... es);
// fires when ANY one of its arguments fires

template <typename... Es> inline event all(Es&&... es);
// fires when ALL of its arguments have fired
```

`any()` is used in `attempt()`. `all()` is available but not heavily used in ctconsensus.

### `attempt()`

```cpp
template <typename T, typename... Es>
task<std::optional<T>> attempt(task<T> t, Es&&... es);
```

**The most important combinator.** Races a task against one or more events (timeouts). Returns:
- `optional<T>` with the task's result if the task finishes first
- `nullopt` if one of the events fires first (task is cancelled)

```cpp
// In ctconsensus — race PROPOSE against failure detector:
std::optional<message> maybe_propose =
    co_await cot::attempt(receive(m_propose), failure_detector(leader));
// maybe_propose is nullopt if the leader timed out
```

### Time functions

```cpp
inline event after(clock::duration);  // fires after a delay
inline event at(clock::time_point);   // fires at a specific simulated time
inline event asap();                  // fires before the next time step
inline clock::time_point now();       // current simulated time
```

**Important:** Time here is **simulated**. `cot::after(1500ms)` doesn't actually wait 1.5 real seconds. The simulated clock advances by 1 tick per coroutine step, and jumps forward to the next scheduled timer when idle.

### `loop()` and `clear()`

```cpp
inline void loop();   // run until all coroutines finish (quiescent)
inline void clear();  // cancel all pending events and coroutines
void reset();         // destroy and recreate the driver
```

`loop()` is called in `main()` to run a simulation until it finishes. `clear()` is called by Nancy when she's done (or sees an error) to shut down all other coroutines. `reset()` is called between seeds to start fresh.

### `driver` (the event loop engine)

```cpp
class driver {
    std::deque<std::coroutine_handle<>> ready_;  // coroutines ready to run
    std::deque<event> asap_;                      // events to fire "soon"
    timer_heap<detail::event_handle> timed_;      // scheduled future events
    clock::time_point now_;                       // current simulated time

    static std::unique_ptr<driver> main;         // the global driver
};
```

The event loop (`loop()`) works like this:
1. While there are coroutines in `ready_`: pop one and resume it (`.resume()`).
2. After each resume: advance simulated time by 1 tick.
3. When `ready_` is empty: fire the next timer from `timed_` (jumping clock forward), which wakes up more coroutines.
4. Repeat until both queues are empty = quiescent.

---

## detail/event_handle.hh

```cpp
class event_handle {
    event_body* eb_ = nullptr;  // raw pointer to the heap-allocated event state
};
```

A **reference-counted smart pointer** to an `event_body`. Like `shared_ptr<event_body>` but lighter weight (implemented manually). Every `event` object contains one `event_handle`. When the last `event_handle` pointing to an `event_body` is destroyed, the `event_body` is freed.

You don't use this directly in ctconsensus — it's internal to cotamer.

---

## detail/cotamer_impl.hh

The gory internals. You don't need to understand every line, but the key structures are:

### `event_body`

```cpp
struct event_body {
    std::atomic<uint32_t> refcount_ = 1;
    uint32_t flags_ = 0;
    small_vector<uintptr_t, 3> listeners_;  // coroutines/quorums waiting on this event
};
```

The heap-allocated state behind an `event`. `listeners_` holds the addresses of coroutines (or quorum bodies) that are waiting for this event to fire.

**The triggered trick:** An event is considered triggered when `listeners_` has been zeroed out by setting its capacity to 0 (`clear_capacity()`). This is a clever optimization — no separate boolean needed.

```cpp
inline void event_body::trigger() {
    // for each listener:
    //   if it's a coroutine → push to driver::main->ready_
    //   if it's a quorum → notify it that one of its members triggered
    // then: listeners_.clear_capacity()  ← mark as triggered
}
```

### `quorum_event_body` (implements `any()` and `all()`)

```cpp
struct quorum_event_body : event_body {
    size_t quorum_;      // how many members need to trigger (1 for any, N for all)
    size_t triggered_;   // how many have triggered so far
    small_vector<event_handle, 3> members_;
};
```

`any(e1, e2, e3)` creates a `quorum_event_body` with `quorum_ = 1`. It registers itself as a listener on all three events. When any one of them fires, `trigger_member()` is called, `triggered_` becomes 1 which equals `quorum_`, so the quorum fires itself, which wakes up any coroutines waiting on it.

### `task_promise<T>` (C++ coroutine machinery)

Every coroutine (function returning `task<T>`) has a `task_promise<T>` allocated on the heap. The C++ runtime calls its methods:

```cpp
std::suspend_never initial_suspend();  // start eagerly (don't suspend at entry)
task_final_awaiter<T> final_suspend(); // on exit: trigger completion, resume continuation
```

```cpp
event_handle completion_;   // event that fires when this task finishes
event_handle interest_;     // event that fires when someone co_awaits this task (lazy tasks)
std::coroutine_handle<> continuation_;  // who's waiting for this task's result
std::variant<monostate, T, exception_ptr> result_;  // the return value or exception
```

### `task_event_awaiter<T>` (what `co_await event` becomes)

```cpp
bool await_ready() { return !eh_ || eh_->triggered(); }  // skip suspension if already done
bool await_suspend(coroutine_handle awaiting) {
    eb->add_listener(coroutine_address);  // register to be woken up
    return true;                          // yes, actually suspend
}
void await_resume() {
    if (driver::clearing) throw clearing_error{};  // propagate shutdown
}
```

When you write `co_await some_event`, the compiler calls these three methods. `await_suspend` registers this coroutine with the event and returns control to the event loop.

### `attempt()` implementation

```cpp
template <typename T, typename... Es>
task<std::optional<T>> attempt(task<T> t, Es&&... es) {
    if (!t.done()) {
        t.start();
        co_await any(t.completion(), std::forward<Es>(es)...);  // race
    }
    if (t.done()) {
        co_return co_await t;   // task won: return its result
    }
    co_return std::nullopt;     // event won: task was cancelled
}
```

`any(t.completion(), timer_event)` creates a quorum(1) over two events. Whichever fires first wins, and the `co_await any(...)` resumes. Then we check which one actually finished.

---

## netsim.hh

The network simulator. All "network communication" between servers is just function calls with simulated delays.

### `channel<T>`

A directed link from one server to another.

```cpp
cot::clock::duration link_delay_ = 20ms;  // how long a message takes to arrive
cot::clock::duration send_delay_ = 1ms;   // how long the sender is "busy" after sending
bool failed_ = false;                      // can be failed/repaired for fault injection
```

```cpp
cot::task<> channel<T>::send(message_type m) {
    if (failed_) {
        co_await cot::after(send_delay_);  // still takes time, but message is dropped
        co_return;
    }
    auto jitter = net_.exponential(200us);  // random delay, exponential distribution
    auto delay = std::min(link_delay_ + jitter, 60s);
    send_after(delay, std::move(m)).detach();  // schedule delivery, don't wait
    co_await cot::after(send_delay_);          // sender "busy" for 1ms
}
```

Two key points:
1. `send()` returns **after the sender's 1ms send delay** — not after the message arrives. The message is delivered independently via `send_after()`.
2. Jitter is **exponential** with mean 200µs — occasionally much larger. This simulates realistic network tail latency.

```cpp
cot::task<> channel<T>::send_after(cot::clock::duration delay, message_type m) {
    co_await cot::after(delay);          // wait for the delivery delay
    to_port_.messageq_.emplace_back(std::move(m));  // put in receiver's queue
    to_port_.receiver_event_.trigger();  // wake up anyone waiting to receive
}
```

### `port<T>`

The receiving end of a server.

```cpp
std::deque<message_type> messageq_;   // queued incoming messages
cot::event receiver_event_;           // fired when a new message arrives
```

```cpp
cot::task<T> port<T>::receive() {
    while (messageq_.empty()) {
        co_await (receiver_event_ = cot::event());  // sleep until woken
    }
    auto m = std::move(messageq_.front());
    messageq_.pop_front();
    auto receive_delay = std::min(net_.exponential(200us), 5s);
    co_await cot::after(receive_delay);  // simulate processing time
    co_return m;
}
```

Note: `receiver_event_ = cot::event()` creates a **new** untriggered event each time (events are one-shot). The old event reference is replaced. When `send_after` calls `receiver_event_.trigger()`, it wakes up the coroutine waiting on the current `receiver_event_`.

### `network<T>`

```cpp
std::map<std::pair<id_type, id_type>, std::unique_ptr<channel_type>> links_;
std::map<id_type, std::unique_ptr<port_type>> inputs_;
```

Lazy-creates channels and ports on demand:
```cpp
channel<T>& network<T>::link(id_type from, id_type to) {
    auto& link = links_[{from, to}];
    if (!link) { link.reset(new channel_type(from, to, *this)); }
    return *link;
}
```

Random distributions available on the network:
- `coin_flip()` — 50/50 boolean
- `uniform(list)` — pick randomly from a list: `net.uniform({"red", "blue"})`
- `exponential(mean)` — exponential distribution, good for network jitter
- `normal(mean, stddev)` — Gaussian distribution

---

## ping.cc

A simple demo showing how to use cotamer + netsim together. Two servers pass a counter back and forth 5 times.

```cpp
cot::task<> ping_server(int id, channel<int>& out, port<int>& in) {
    int received = 0;
    if (id == 0) {
        co_await out.send(0);  // server 0 starts the ping
    }
    while (received < 5) {
        int msg = co_await in.receive();  // wait for a message
        ++received;
        co_await out.send(msg + 1);       // send back incremented value
    }
}

int main(...) {
    network<int> net;
    ping_server(0, net.link(0, 1), net.input(0)).detach();
    ping_server(1, net.link(1, 0), net.input(1)).detach();
    cot::loop();  // run until both finish
}
```

Key insight: `ping_server(0, ...)` and `ping_server(1, ...)` both run "concurrently" even though they're on one thread. They take turns in the event loop — when server 0 does `co_await in.receive()`, it suspends, server 1 runs, does `co_await out.send(...)`, which delivers a message and triggers server 0's `receiver_event_`, waking it back up.

---

## ctconsensus.cc

★ **The main file.** Implements the Chandra-Toueg consensus algorithm.

### The `server` struct

```cpp
struct server {
    int id_;           // my ID: in [0, N)
    int N_;            // total number of servers
    network_type& net_;
    port_type& my_port_;
    std::string color_;  // my current preferred color ("red" or "blue")

    uint64_t round_ = 1;       // current protocol round
    uint64_t color_round_ = 0; // the round in which I last updated my color
    bool decided_ = false;

    std::deque<message> stash_;  // messages from current/future rounds saved for later
};
```

### `failure_detector()`

```cpp
cot::event server::failure_detector(int leader) {
    (void) leader;           // leader ID ignored — simple timeout
    return cot::after(1500ms);
}
```

Returns an event that fires after 1500ms of simulated time. In a real system you'd check if the leader has crashed. Here: if we haven't heard from the leader in 1500ms, we assume it failed.

### `receive()` — the message filter

```cpp
cot::task<message> server::receive(message_type mt) {
    size_t stash_size = stash_.size();

    while (!decided_) {
        message m;
        if (stash_size > 0) {
            --stash_size;
            m = pop_stash();     // check stash first (messages buffered earlier)
        } else {
            m = co_await my_port_.receive();  // actually receive from network
        }

        if (m.type == m_decide) {
            color_ = m.color;
            decided_ = true;
            break;
        }

        if (m.type != mt || m.round != round_) {
            if (m.round >= round_) {
                stash_.push_back(m);  // from current or future round → save for later
            }
            // messages from past rounds are dropped
            continue;
        }

        co_return m;  // this is the message we wanted
    }

    // If decided, return a fake message so the caller's logic still works
    co_return message{mt, round_, color_, color_round_, true};
}
```

**Why the stash?** Messages arrive asynchronously and may be out of order relative to the protocol. If we're in round 3 phase 2 and receive a round 4 PREPARE, we can't process it yet (we're not in round 4). But we can't throw it away either — we'll need it when round 4 starts. So it goes in the stash.

When `receive()` is called next time, it checks the stash first (for messages already buffered from before), then receives fresh ones.

### `consensus()` — the main algorithm

```cpp
cot::task<> server::consensus() {
    while (!decided_) {
        int leader = round_ % N_;  // leader rotates: round 1 → server 1, round 2 → server 2, etc.
```

#### Phase 1: Every server sends PREPARE to the leader

```cpp
        co_await net_.link(id_, leader).send(
            prepare_message(round_, color_, color_round_)
        );
```

`PREPARE(round, my_color, color_round)` tells the leader: "I prefer `my_color`, which I adopted in round `color_round`."

#### Phase 2: Leader collects >N/2 PREPAREs

```cpp
        if (id_ == leader) {
            int received_prepare = 0;
            while (received_prepare <= N_ / 2) {
                auto m = co_await receive(m_prepare);
                ++received_prepare;
                if (m.color_round > color_round_) {
                    color_ = m.color;
                    color_round_ = m.color_round;
                }
            }
        }
```

The leader waits until it has `N/2 + 1` PREPAREs (strict majority). For each one, it checks if the sender's `color_round` is higher than its own — if so, it adopts that color. This ensures the leader always proposes the **most recently committed** color.

**Why this is safe:** If a color was decided in round R (meaning a majority of servers ACKed it), then in round R+1, the new leader will receive those servers' PREPAREs with `color_round = R`, which is the highest possible. So it's forced to propose the already-decided color. Consensus is preserved across rounds.

#### Phase 3: Leader broadcasts PROPOSE

```cpp
        if (id_ == leader) {
            auto propose = propose_message(round_, color_);
            for (int j = 0; j != N_; ++j) {
                co_await net_.link(id_, j).send(propose);
            }
        }
```

Leader sends its chosen color to everyone (including itself).

#### Phase 4: Each server waits for PROPOSE (or timeout)

```cpp
        std::optional<message> maybe_propose =
            co_await cot::attempt(receive(m_propose), failure_detector(leader));

        if (decided_) {
            break;
        } else if (maybe_propose) {
            color_ = maybe_propose->color;  // adopt the leader's color
            color_round_ = round_;          // record that we adopted it this round
        }
        co_await net_.link(id_, leader).send(
            ack_message(round_, (bool) maybe_propose)
        );
```

`attempt(receive(m_propose), failure_detector(leader))` races:
- `receive(m_propose)` — waiting for PROPOSE from leader
- `failure_detector(leader)` — a 1500ms timeout

If PROPOSE arrives: adopt the color, set `color_round_ = round_`, send ACK(true).
If timeout: don't change color, send ACK(false) — effectively a NACK.

#### Phase 5: Leader counts ACKs

```cpp
        if (id_ == leader) {
            int success = 0, total = 0;
            while (total <= N_ / 2) {
                auto m = co_await receive(m_ack);
                if (m.ack) { ++success; }
                ++total;
            }
            if (decided_) {
                break;
            } else if (success > N_ / 2) {
                decided_ = true;  // majority ACKed → we can decide!
                break;
            }
        }
```

Leader waits for `N/2 + 1` ACKs. If more than half of those are positive (`success > N/2`), the leader knows a majority of servers adopted its color. It decides.

If not enough ACKs, the round failed. Move to the next round.

#### Phase 6: Advance round

```cpp
        ++round_;
        co_await cot::after(10ms);  // brief pause before next round
    }
```

`color_round_` is NOT reset — each server keeps track of the round in which it last accepted a proposal. This information is carried into the next round's PREPARE.

#### After deciding: broadcast DECIDE

```cpp
    auto decide = decide_message(color_);
    co_await net_.link(id_, nancy_id).send(decide);  // tell Nancy
    for (int j = 0; j != N_; ++j) {
        if (j != id_) {
            co_await net_.link(id_, j).send(decide);  // tell all peers
        }
    }
```

When any server decides, it tells everyone — Nancy (the validator) and all other servers. A server that receives a DECIDE in `receive()` also decides (updates `color_`, sets `decided_ = true`).

### Nancy

```cpp
cot::task<> nancy(port<message>& my_port, int N, std::string required_consensus) {
    cot::event stopper;
    while (!stopper.triggered()) {
        auto m = co_await cot::attempt(my_port.receive(), stopper);
        if (!m) break;

        // Validate: must be DECIDE, must be red or blue
        // Validate: must match previously seen consensus color

        consensus = m->color;
        ++received;
        if (received > N/2 && stopper.empty()) {
            stopper = cot::after(10s);  // got majority → wait 10s for stragglers
        }
    }

    if (received <= N/2) {
        // ERROR: not enough servers decided
    }
    nancy_approves = true;

done:
    cot::clear();  // shut down all other coroutines
}
```

Nancy collects DECIDE messages. She waits until she has `> N/2` of them, then waits another 10 simulated seconds for any remaining servers to report in. She validates:
1. All decisions are the same color.
2. If all servers started with the same color (`required_consensus != ""`), the decision must be that color.

`required_consensus` is set to the common color if all servers started with the same one (e.g., all started "red"). In that case, the algorithm **must** decide "red" — there's no excuse to decide "blue". This catches buggy implementations that ignore initial values.

### `try_one_seed()`

```cpp
static bool try_one_seed(ctconsensus::network_type& net, std::optional<unsigned long> seed) {
    net.clear();   // reset network (old ports get destroyed, triggering cleanup)
    cot::reset();  // destroy old event loop state, create fresh one

    if (seed) { net.randomness().seed(*seed); }

    for (int i = 0; i != N; ++i) {
        std::string color = net.uniform({"red", "blue"});
        // track if all servers start with same color
        servers.emplace_back(i, N, net, color);
        servers.back().consensus().detach();
    }

    ctconsensus::nancy(net.input(ctconsensus::nancy_id), N, required_consensus).detach();

    cot::loop();  // run the simulation to completion

    return ctconsensus::nancy_approves;
}
```

`net.clear()` before `cot::reset()` is important: clearing the network destroys port objects, which triggers their destructors, which trigger their `receiver_event_` (to wake up any stuck coroutines). Then `cot::reset()` cleanly destroys the driver.

### `main()` — running multiple seeds

```cpp
if (seed_count > 0) {
    // Run seed_count simulations with random seeds
    // Stop at the first failure and print the failing seed
    // (so you can reproduce it with -S seed)
}
```

`-R 10000` runs 10,000 simulations. Each one picks a random seed, deterministically plays out the consensus algorithm with that seed's random delays. If any fails, it prints the seed so you can debug it.

---

## ctstubborn.cc

The same as `ctconsensus.cc` but with a **stubborn server** extension. A stubborn server refuses to acknowledge or accept a color other than its own starting color.

The `/* STUBBORN */ ... /* END STUBBORN */` blocks mark every change:

### New field in `server`

```cpp
bool stubborn_ = false;
```

### In `receive()` — stubborn servers ignore DECIDE messages with wrong color

```cpp
if (m.type == m_decide) {
    /* STUBBORN */
    if (stubborn_ && m.color != color_) {
        continue;  // pretend this DECIDE never happened
    }
    /* END STUBBORN */
    color_ = m.color;
    decided_ = true;
    break;
}
```

A stubborn server will never accept a DECIDE that says a different color from its initial preference. It will keep running the consensus loop forever (or until it times out).

### In Phase 2 — stubborn leader ignores PREPAREs with wrong color

```cpp
if (stubborn_ && m.color != color_) {
    continue;  // doesn't count this PREPARE toward the majority
}
if (m.color_round > color_round_) {
    color_ = m.color; color_round_ = m.color_round;
}
```

A stubborn leader won't update its color based on others' PREPAREs, and won't count votes from servers that have a different color. This means it will always propose its own color.

### In Phase 4 — stubborn server rejects PROPOSE with wrong color

```cpp
/* STUBBORN */
if (stubborn_ && maybe_propose && maybe_propose->color != color_) {
    maybe_propose = std::nullopt;  // treat it as if the leader failed
}
/* END STUBBORN */
```

Even if the PROPOSE arrives on time, a stubborn server pretends it didn't — it sends ACK(false) as if the leader timed out.

### In `main()` — each server is stubborn with 0.1% probability

```cpp
if (net.coin_flip(0.001)) {
    servers.back().set_stubborn(true);
}
```

One in a thousand servers is stubborn. At this rate, with 3 servers, the probability of having a stubborn server in any given run is about 0.3%. Running `-R 10000` tests gives you a good chance of hitting a stubborn scenario.

**Effect on consensus:** A stubborn server can break the algorithm because:
- It inflates the leader's majority count by refusing non-matching PREPAREs
- It never accepts a proposal of the other color
- If it becomes the leader, it will always propose its own color regardless of what the majority says

This can cause two different servers to simultaneously believe different colors were decided, which is a **consensus violation**.

---

## How all the files connect

```
main() in ctconsensus.cc / ctstubborn.cc
   │
   ├── creates network<message>          ← netsim.hh
   ├── creates N server objects          ← ctconsensus_msgs.hh for message types
   ├── calls server::consensus().detach()
   ├── calls nancy(...).detach()
   └── calls cot::loop()                 ← cotamer.hh drives everything

server::consensus()
   ├── co_await net_.link(id_, leader).send(...)   ← channel<message>::send()
   ├── co_await receive(m_prepare)                 ← port<message>::receive()
   └── co_await cot::attempt(receive(m_propose), failure_detector(leader))
                │                         │
                │                         └── cot::after(1500ms)
                └── port::receive() → co_await receiver_event_

All co_await expressions → cotamer event loop
   ├── event_body holds waiting coroutines
   ├── trigger() pushes them to driver::main->ready_
   └── driver::loop() resumes them one at a time
```

---

## Protocol correctness summary

**Safety** (no two servers decide different values): Guaranteed by the `color_round` mechanism. Once a value is decided (majority ACKed), future leaders must propose the same value because they'll see it in PREPAREs with the highest `color_round`.

**Liveness** (all servers eventually decide): Guaranteed *if* the failure detector is eventually accurate — i.e., eventually a leader is elected and stays alive long enough for the full round to complete.

**What stubborn servers break:** Safety. A stubborn leader + specific timing can cause conflicting decisions.
