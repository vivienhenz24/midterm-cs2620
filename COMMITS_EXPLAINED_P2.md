# Pset 2 — Every Commit Explained Line by Line

Each branch/commit corresponds to one feature from TURNIN.md. In order:

---

## Commit 1 — `8f0c03d` (branch: `pset2/jitter_impl`)
**"5ms expo jitter" — Add exponential jitter to message delivery**

**Failing seed:** `build/ctconsensus -S 7546823698925790056`

### What changed in `netsim.hh`

**New member on `channel<T>`:**
```cpp
network<T>& net_;                        // added: reference to network (needed to call net_.exponential())
cot::clock::duration jitter_mean_ = 5ms; // added: mean of the exponential jitter distribution
```
Before this commit, `channel` already stored `to_port_` and `verbose_` but didn't keep a reference to the network itself. Adding `net_` lets the channel call `net_.exponential()` during `send()`.

**Constructor updated:**
```cpp
// Before:
: from_(from), to_port_(net.input(to)), verbose_(net.verbose())
// After:
: from_(from), net_(net), to_port_(net.input(to)), verbose_(net.verbose())
```
The initializer list now stores the network reference. Order matters in C++ initializer lists — `net_` must come before `to_port_` in the list because it's declared before it in the struct.

**`send()` updated:**
```cpp
// Before:
send_after(link_delay_, std::move(m)).detach();

// After:
auto expo_delay = link_delay_ + net_.exponential(jitter_mean_);
send_after(expo_delay, std::move(m)).detach();
```
`net_.exponential(jitter_mean_)` draws a sample from an exponential distribution with mean 5ms. An exponential distribution has a long right tail — most values are small (under 5ms) but occasionally it produces very large values (20ms, 50ms, etc.). This simulates real network behavior where most packets arrive quickly but some get stuck.

**Why 5ms is the sweet spot:** At 5ms mean, the jitter is sometimes large enough that:
- A PROPOSE message arrives after the failure detector timeout has already fired
- A server suspects the leader is dead and moves to the next round
- Meanwhile, the leader's PROPOSE eventually arrives and some servers ACK it

This creates a window where two different rounds can have conflicting majority ACKs, potentially breaking safety.

---

## Commit 2 — `ca5dda7` (branch: `pset2/server_failure`)
**"add server failure" — Lazy server crash simulation in `netsim.hh`**

**Failing seed:** `build/ctconsensus -S 270601833849278528`

### What changed in `netsim.hh`

**New private state on `network<T>`:**
```cpp
std::map<id_type, cot::clock::time_point> source_fail_at_;  // when each server crashes
std::map<id_type, bool> source_failed_;                      // whether each server has crashed yet
```
Two maps keyed by server ID. `source_fail_at_` stores the scheduled crash time for each server. `source_failed_` tracks whether we've actually applied the failure (failed all outgoing links).

**New method `source_failed(id_type src)`:**
```cpp
template <typename T>
inline bool network<T>::source_failed(id_type src) {
    if (src < 0) {
        return false;  // Nancy (id = -1) never fails
    }
```
Nancy has `nancy_id = -1`. We skip failure logic for her.

```cpp
    auto it = source_fail_at_.find(src);
    if (it == source_fail_at_.end()) {
        cot::clock::time_point fail_time = cot::clock::time_point::max(); // default: never fails
        if (coin_flip(0.15)) {                                             // 15% chance of failing
            fail_time = cot::now() + uniform(20ms, 2000ms);               // random time in [20ms, 2s]
        }
        it = source_fail_at_.emplace(src, fail_time).first;
    }
```
**Lazy initialization:** The first time server `src` tries to send anything, we decide its fate. `coin_flip(0.15)` = 15% chance it eventually fails. If it does fail, we pick a random crash time between 20ms and 2000ms from now. The result is stored so future calls return the same fate.

```cpp
    if (!source_failed_[src] && cot::now() >= it->second) {
        source_failed_[src] = true;
        for (auto& [ids, link] : links_) {
            if (ids.first == src) {
                link->fail();   // fail all outgoing links from this server
            }
        }
    }
    return source_failed_[src];
}
```
Once the crash time is reached, we mark the server as failed and call `fail()` on every outgoing channel from it. Future `send()` calls on those links will hit the `if (failed_)` branch and drop the message.

**`send()` updated to check for crashes:**
```cpp
cot::task<> channel<T>::send(message_type m) {
    net_.source_failed(source());   // ← added: check if this sender has crashed

    if (failed_) {                  // this is now set by source_failed() above
        co_await cot::after(send_delay_);
        co_return;
    }
    ...
}
```
Every time a server tries to send a message, we first check if it should have crashed by now. If yes, `source_failed()` calls `fail()` on the link, and the very next check `if (failed_)` drops the message.

**`clear()` updated:**
```cpp
void network<T>::clear() {
    links_.clear();
    inputs_.clear();
    source_fail_at_.clear();   // ← reset crash schedule
    source_failed_.clear();    // ← reset crash state
}
```
Between seeds, the crash state is wiped. Each new simulation starts with a fresh random failure pattern.

**Why this breaks consensus:** If the leader of round R crashes mid-phase (after some servers ACK but before the leader can decide), those servers are stuck waiting. The next round elects a new leader but the crash means some servers never move on, stalling the protocol.

---

## Commit 3 — `b92d4e3` (branch: `pset2/computation_delay`)
**"add computation delay" — Simplify receive-side processing delay**

**Failing seed:** `build/ctconsensus -S 10389910843257624290`

### What changed in `netsim.hh`

This is actually a **simplification** of existing code in `port<T>::receive()`:

```cpp
// Before:
auto receive_delay = std::min(net_.exponential(200us), cot::clock::duration(5s));
if (verbose_) {
    auto delay_us = std::chrono::duration_cast<std::chrono::microseconds>(receive_delay).count();
    std::print("{}: {} receive-delay({}us)\n", cot::now(), id(), delay_us);
}
co_await cot::after(receive_delay);

// After:
co_await cot::after(std::min(net_.exponential(200us), cot::clock::duration(5s)));
```

Same behavior: when a message is dequeued, the coroutine waits for a random exponential delay (mean 200µs, capped at 5s) before returning it. This simulates the receiver being "busy" processing the message.

The only real change is removing the verbose print statement for the receive delay. The computation delay itself was already in the handout — this commit didn't add it.

**Why this matters for consensus:** A slow receiver can cause a server to miss the failure detector window. If a server is computing slowly when a PROPOSE arrives, by the time it processes the message, the failure detector timeout may have already fired, causing the server to send ACK(false) even though the leader is alive.

---

## Commit 4 — `92e58fb` + `e0d3ed5` (branch: `pset2/tiktok`)
**"i luv tiktok" + "tiktok impl" — Geography-aware network delays**

**Failing seed:** `build/ctconsensus -S 8791656160852373007`

Two commits: `92e58fb` adds the topology system to `netsim.hh`, `e0d3ed5` bumps N to 500.

### What changed in `netsim.hh` (`92e58fb`)

**New constants and struct on `network<T>`:**
```cpp
static constexpr int num_conts = 5;        // 5 continents
static constexpr int racks_per_cont = 16;  // 16 server racks per continent

struct loc_t {
    int continent;  // which continent (0-4)
    int rack;       // which rack within that continent (0-15)
};
```

**New private member:**
```cpp
std::unordered_map<id_type, loc_t> where_;  // server → location assignment
```
Each server gets a random continent and rack the first time it sends.

**`get_loc(id)` — lazy location assignment:**
```cpp
template <typename T>
inline const typename network<T>::loc_t& network<T>::get_loc(id_type id) {
    if (id < 0) {
        return where_.emplace(id, loc_t{0, 0}).first->second; // Nancy → continent 0, rack 0
    }
    auto [it, inserted] = where_.emplace(
        id,
        loc_t{ uniform(0, num_conts - 1), uniform(0, racks_per_cont - 1) }
    );
    return it->second;
}
```
`emplace` only inserts if the key doesn't already exist. So the location is assigned **once** and then remembered. Calling `get_loc(5)` twice always returns the same result.

**`link_delay_sample(src, dst)` — the RTT table:**
```cpp
constexpr std::array<std::array<cot::clock::duration, 5>, 5> cont_rtt = {{
    {{2ms,  70ms,  90ms, 140ms, 170ms}},  // continent 0 → [0,1,2,3,4]
    {{70ms,  2ms, 160ms, 110ms, 190ms}},  // continent 1 → [0,1,2,3,4]
    {{90ms, 160ms,  2ms, 180ms, 120ms}},  // continent 2 → [0,1,2,3,4]
    ...
}};
```
A 5×5 RTT table (in milliseconds). `cont_rtt[a][b]` is the round-trip time between continent A and continent B divided by 2 (one-way). Diagonal is 2ms (same continent).

```cpp
const auto& a = get_loc(src);
const auto& b = get_loc(dst);

auto ocean = cont_rtt[a.continent][b.continent] / 2;  // intercontinental one-way
auto dc = cot::clock::duration(2ms);
if (a.continent == b.continent) {
    auto extra = (a.rack == b.rack ? 300us : 2ms);    // same rack = 300µs, cross-rack = 2ms
    dc += cot::clock::duration(extra);
}
auto wiggle = exponential(3ms);                        // random jitter
return std::min(ocean + dc + wiggle, 60s);
```
The delay is: intercontinental RTT/2 + datacenter overhead + exponential jitter (mean 3ms), capped at 60s.

**`send()` updated to use topology delay:**
```cpp
// Before:
auto jitter = net_.exponential(200us);
auto delay = std::min(link_delay_ + jitter, 60s);

// After:
auto delay = net_.link_delay_sample(source(), destination());
```
The fixed 20ms `link_delay_` is gone. Now every send computes its delay based on which continents the sender and receiver are on.

**`clear()` updated:**
```cpp
void network<T>::clear() {
    links_.clear();
    inputs_.clear();
    where_.clear();   // ← reset all location assignments
}
```

### What changed in `ctconsensus.cc` (`e0d3ed5`)

```cpp
// Before:
static int N = 3;
// After:
static int N = 500;
```

500 servers. With cross-continental delays of 70–210ms, the 1500ms failure detector fires much more often — a leader on continent 3 trying to reach a server on continent 4 (210ms one-way, 420ms round-trip) might just barely make the timeout. With 500 servers, many rounds will have at least one slow cross-continental path, creating lots of opportunities for stale PROPOSE messages.

---

## Commit 5 — `14c8d38` (branch: `pset2/disable_failure`)
**"with randomness its better" — Probabilistic failure detector disabling**

**Failing seed:** `build/ctconsensus -S 13951742300721886767`

### What changed in `ctconsensus_disable_failure.cc`

This is a **separate file** (`ctconsensus_disable_failure.cc`), not a modification of the main `ctconsensus.cc`.

**`failure_detector()` changed:**
```cpp
// Before:
cot::event server::failure_detector(int leader) {
    (void) leader;
    return cot::after(15min);  // basically disabled — 15 min is forever
}

// After:
cot::event server::failure_detector(int leader) {
    (void) leader;
    if (net_.coin_flip(0.1)) {
        return cot::after(15min);  // 10% chance: failure detector is "off"
    } else {
        return cot::after(1500ms); // 90% chance: normal 1500ms timeout
    }
}
```
With 10% probability per server per round, a server's failure detector effectively never fires. That server will wait 15 simulated minutes for a PROPOSE before giving up.

**What this causes:** If the leader crashes (or is slow), 90% of servers will timeout and move to the next round, electing a new leader. But 10% of servers will keep waiting for the old leader's PROPOSE. When the new leader sends its PROPOSE, those stuck servers won't receive it (they're waiting for a different round's PROPOSE). The stuck servers eventually ACK nobody, never advancing.

**Nancy's impatience timeout also changed:**
```cpp
// Before:
co_await cot::after(15min);

// After:
co_await cot::after(1500ms);
```
Without this change, Nancy would wait 15 minutes and you'd never see failures in testing. With 1500ms, Nancy times out quickly if consensus doesn't complete, making failures visible.

**Why it needed more servers to show failures:** With N=3, even if 1 server is stuck, the other 2 can still reach majority (majority = 2). With more servers (N=9 based on the code), you need 5 for majority, and if 1 server per round is stuck with 10% probability, you often fail to reach a clean majority.

---

## Commit 6 — `6c11068` (branch: `pset2/drop_retransmission`)
**"drop retransmission" — Only the original decider broadcasts DECIDE**

**Failing seed:** `build/ctconsensus -S 16584794838341358830`

### What changed — new file `ctconsensus_drop.cc`

This is a new file implementing a subtly broken variant. The main changes from the correct protocol:

**New field on `server`:**
```cpp
bool i_started_decision_ = false;
```
Tracks whether *this* server is the one who originally decided (Phase 5 leader logic).

**Phase 5 — mark who originally decided:**
```cpp
} else if (success > N_ / 2) {
    decided_ = true;
    i_started_decision_ = true;  // ← added: I am the original decider
    break;
}
```

**Decision broadcast — the broken "optimization":**
```cpp
// Correct version (ctconsensus.cc):
auto decide = decide_message(color_);
co_await net_.link(id_, nancy_id).send(decide);  // tell Nancy
for (int j = 0; j != N_; ++j) {
    if (j != id_) {
        co_await net_.link(id_, j).send(decide);  // tell everyone
    }
}

// Broken version (ctconsensus_drop.cc):
auto decide = decide_message(color_);
if (i_started_decision_) {
    // Only the original decider broadcasts to peers
    for (int j = 0; j != N_; ++j) {
        if (j != id_) {
            co_await net_.link(id_, j).send(decide);
        }
    }
}
// Everyone tells Nancy (but only original decider tells peers)
co_await net_.link(id_, nancy_id).send(decide);
```

**The bug:** In the correct protocol, every server that receives a DECIDE rebroadcasts it to all others. This creates a chain reaction ensuring everyone eventually hears about the decision. In the broken version, only the single original leader broadcasts. If that leader's DECIDE messages get dropped or delayed, no one re-broadcasts them. Servers that never receive DECIDE keep running the consensus loop, never report to Nancy, and Nancy times out waiting for `N/2 + 1` DECIDEs.

With N=9 (set in this file), majority = 5. If any DECIDE messages are dropped en route, Nancy might receive only 1 or 2 DECIDEs before timing out, triggering `*** ERROR! *** Nancy terminated before consensus`.

**Also N is set to 9:**
```cpp
static int N = 9;
```

---

## Commit 7 — `545703b` (branch: `pset2/internal_state`)
**"internal state" — Delete `color_round_` update after adopting PROPOSE**

**Failing seed:** `build/ctconsensus -S 8385295094591314330`

### What changed in `ctconsensus.cc`

**One line deleted in Phase 4:**
```cpp
// Before (correct):
} else if (maybe_propose) {
    color_ = maybe_propose->color;
    color_round_ = round_;          // ← THIS LINE WAS DELETED
}

// After (broken):
} else if (maybe_propose) {
    color_ = maybe_propose->color;
    // color_round_ is NOT updated
}
```

**Also N bumped to 100:**
```cpp
static int N = 100;
```

### Why this breaks consensus

`color_round_` is the round in which a server last **accepted a proposal**. It's sent in every PREPARE message. The leader uses it to pick the most recently committed color.

**The invariant `color_round_` enforces:**
> If a value V was proposed and majority-ACKed in round R, then in round R+1, the new leader will receive PREPAREs with `color_round = R`, which is the highest possible, so it MUST propose V again.

**What happens without the update:**
- Round 1: Server 2 accepts PROPOSE("red"). Should set `color_round_ = 1`. Instead `color_round_` stays 0.
- Round 2: Server 2 sends PREPARE with `color_round = 0`.
- The new leader sees `color_round = 0` from server 2 and might see `color_round = 0` from everyone (since no one updated it).
- The leader is free to propose its own initial color even if "red" had just been accepted.

In other words: the mechanism that propagates "which color was most recently committed" is broken. Servers carry stale `color_round_` values even after changing their color. Future leaders can't tell who has adopted the newer color, so they might overwrite a nearly-committed value with a different one, leading to two different values being simultaneously decided by different subsets of servers.

---

## Summary

| Commit | Branch | Change | Bug type |
|---|---|---|---|
| `8f0c03d` | `jitter_impl` | Add 5ms exponential jitter to link delay | Network timing creates race conditions |
| `ca5dda7` | `server_failure` | 15% chance server crashes at random time | Leader crashes mid-round, stalls protocol |
| `b92d4e3` | `computation_delay` | Simplify receive-side delay (was already there) | Slow receivers miss failure detector windows |
| `92e58fb`+`e0d3ed5` | `tiktok` | 5-continent RTT table + N=500 | Long cross-ocean delays overwhelm 1500ms timeout |
| `14c8d38` | `disable_failure` | 10% chance failure detector returns 15min timeout | Some servers wait forever for dead leader |
| `6c11068` | `drop_retransmission` | Only original decider broadcasts DECIDE | DECIDE never reaches all servers → liveness failure |
| `545703b` | `internal_state` | Delete `color_round_ = round_` update | Leader can't track freshness → safety violation |
