# Pset 2 — Exam-Style Questions

Each question below is the kind of long-form question that could appear as the pset2 question on the midterm. Practice writing out full answers.

---

## Question 1 — The Chandra-Toueg Algorithm End to End

**You have N=3 servers (IDs 0, 1, 2) running the Chandra-Toueg consensus algorithm. Server 0 starts with color "red", servers 1 and 2 start with "blue". The failure detector timeout is 1500ms. Link delay is 20ms. Walk through a complete, successful consensus run.**

**(a)** Identify the leader for round 1. Write out every message sent during round 1, in the order they are sent, in the format: `sender → receiver: TYPE(round, color, color_round)`. For each message, identify which phase of the algorithm it belongs to.

**(b)** Draw a space-time diagram for round 1. Time goes down, servers are columns. Show every message as an arrow. Label each arrow with the message type and key fields. Mark which server decides and when the DECIDE messages propagate.

**(c)** After round 1 succeeds, the leader has `color_round_ = 1` for some servers. Explain precisely: which servers have `color_round_ = 1` after round 1, which have `color_round_ = 0`, and why. What would the PREPARE messages look like if a round 2 were needed?

**(d)** Explain why the leader picks the color with the highest `color_round_` from all the PREPAREs it receives. Give a concrete scenario with 3 servers where picking the wrong color (e.g., your own) would violate safety. Walk through the invariant that `color_round_` maintains across rounds.

**(e)** What is Nancy's role? Write out exactly what checks Nancy performs when she receives DECIDE messages. Under what conditions does she set `nancy_approves = true`? What would happen if the consensus algorithm decided "red" in one run and "blue" in the next run on the same seed — would Nancy catch this?

### Answer

**(a)** With `N=3`, the round-1 leader is `1` because the code uses `leader = round_ % N`. The round-1 messages are:

1. `0 -> 1: PREPARE(1, red, 0)` Phase 1
2. `1 -> 1: PREPARE(1, blue, 0)` Phase 1
3. `2 -> 1: PREPARE(1, blue, 0)` Phase 1
4. `1 -> 0: PROPOSE(1, blue)` Phase 3
5. `1 -> 1: PROPOSE(1, blue)` Phase 3
6. `1 -> 2: PROPOSE(1, blue)` Phase 3
7. `0 -> 1: ACK(1, true)` Phase 4
8. `1 -> 1: ACK(1, true)` Phase 4
9. `2 -> 1: ACK(1, true)` Phase 4
10. `1 -> Nancy: DECIDE(blue)` after Phase 5 succeeds
11. `1 -> 0: DECIDE(blue)` decision dissemination
12. `1 -> 2: DECIDE(blue)` decision dissemination
13. `0 -> Nancy: DECIDE(blue)` after learning DECIDE
14. `0 -> 1: DECIDE(blue)` rebroadcast
15. `0 -> 2: DECIDE(blue)` rebroadcast
16. `2 -> Nancy: DECIDE(blue)` after learning DECIDE
17. `2 -> 0: DECIDE(blue)` rebroadcast
18. `2 -> 1: DECIDE(blue)` rebroadcast

Leader 1 keeps blue because all received `color_round` values are 0, so there is no fresher accepted value to override its local color.

**(b)** A round-1 space-time diagram is:

```text
time
down      server 0              server 1 (leader)          server 2

          PREPARE(1,red,0)  ->
                               <- PREPARE(1,blue,0)
                                                          PREPARE(1,blue,0) ->

          <- PROPOSE(1,blue)
                               <- PROPOSE(1,blue)   (self-send)
                                                          <- PROPOSE(1,blue)

          ACK(1,true)      ->
                               ACK(1,true) ->       (self-send)
                                                          ACK(1,true)      ->

                               decide blue
                               DECIDE(blue) -> Nancy
          <- DECIDE(blue)
                                                          <- DECIDE(blue)

          DECIDE(blue) -> Nancy
          DECIDE(blue) -> 1,2
                                                          DECIDE(blue) -> Nancy
                                                          DECIDE(blue) -> 0,1
```

Server 1 decides after receiving more than `N/2 = 1` true ACKs in Phase 5. The DECIDE flood then causes servers 0 and 2 to decide and rebroadcast.

**(c)** After round 1, every server that actually accepted the leader's proposal has `color_round_ = 1`. In this successful run, all three servers received `PROPOSE(1, blue)` before their failure detector fired, so servers 0, 1, and 2 all end round 1 with `color_ = blue` and `color_round_ = 1`. If round 2 were needed, their PREPAREs would all look like `PREPARE(2, blue, 1)`.

**(d)** The leader chooses the color attached to the highest `color_round_` because that field records the latest round in which a server accepted a proposal. Example: in round 1, leader 1 gets servers 1 and 2 to accept red, so both store `(red,1)`. If round 2 leader 2 ignored those PREPARE values and proposed its own blue, servers 0 and 2 could accept blue and decide it, even though red had already been accepted by a majority in round 1. That would violate safety. The invariant is: once a majority has accepted value `V` in round `R`, every later majority intersects that old majority, so some later leader must see `color_round_ >= R` carrying `V` and re-propose `V`.

**(e)** Nancy is an external checker, not a participant. For every received message she checks:

1. The message type is `DECIDE`.
2. The color is valid, meaning `"red"` or `"blue"`.
3. If `required_consensus` is nonempty, the decided color matches that required value.
4. All DECIDEs seen so far carry the same color.
5. She eventually receives `> N/2` matching DECIDEs.

Once she has more than `N/2` matching DECIDEs, she starts a 10-second simulated stopper to catch any late conflicting DECIDE. If the stopper fires with no conflict and she has a quorum, she sets `nancy_approves = true`. She would not compare different runs against each other: each seed run resets Nancy. So "red in one run and blue in the next run" would not itself be an error unless a run's initial colors required a unique consensus and that single run violated it.

---

## Question 2 — Round Failure and the Failure Detector

**Server 0 is the leader of round 1. Due to network jitter, Server 0's PROPOSE message to Server 1 takes 2000ms to arrive (well past the 1500ms failure detector timeout). Walk through exactly what happens.**

**(a)** Draw a space-time diagram showing:
- Server 0 sending PREPAREs and collecting responses
- Server 0 sending PROPOSE to all
- Server 1's failure detector firing at 1500ms
- The ACK messages sent
- The outcome of round 1
- The beginning of round 2

**(b)** When Server 1's failure detector fires, it sends `ACK(round=1, ack=false)`. What does `ack=false` mean semantically? Server 0 receives two ACKs — one true (from Server 2, who got PROPOSE in time) and one false (from Server 1). Walk through Server 0's Phase 5 logic: does it decide? Does round 1 succeed?

**(c)** The delayed PROPOSE(round=1, color=red) from Server 0 arrives at Server 1 at t=2000ms. Server 1 is now in round 2. What does Server 1 do with this message? Walk through the `receive()` function's stash logic. What is `stash_size` for and why is it necessary?

**(d)** Round 2 begins with Server 1 as leader. Server 2 has `color_ = "red"` and `color_round_ = 1` (it accepted the PROPOSE in round 1). Server 1 has `color_ = "blue"` and `color_round_ = 0`. Server 0 has `color_ = "red"` and `color_round_ = 0`. Walk through round 2's PREPARE collection. What color does Server 1 (as leader) choose to PROPOSE? Why is this safe?

**(e)** This scenario (jitter causing failure detector to fire) is the basis of your `pset2/jitter_impl` branch. Explain how, under adversarial timing, this scenario could lead to two servers deciding **different** colors (a safety violation). What exact sequence of events is required?

### Answer

**(a)** The round-1 picture is:

```text
time
down      server 0 (leader)         server 1                    server 2

          PREPAREs exchanged / collected
          PROPOSE(1,red) -> 0       PROPOSE(1,red) -X-> delayed 2000ms
          PROPOSE(1,red) --------------------------------------> arrives on time

                                     t = 1500ms failure detector fires
                                     ACK(1,false) -------------->
                                                                   ACK(1,true) ------->

          receives one false ACK and one true ACK
          does not get majority of true ACKs
          round 1 fails

                                     increments to round 2
```

Server 2 accepts red and replies true. Server 1 times out waiting for the PROPOSE, replies false, and advances.

**(b)** `ACK(false)` means "I did not receive and accept the leader's proposal for this round before my failure detector fired." In Phase 5, the leader counts both total ACKs and successful ACKs. With `N=3`, the loop runs until it has more than 1 total ACK. If server 0 gets one `ACK(true)` and one `ACK(false)`, then `total = 2` but `success = 1`, which is not `> N/2`. So server 0 does not decide. Round 1 fails.

**(c)** When the delayed `PROPOSE(1, red)` reaches server 1 at `t=2000ms`, server 1 is already in round 2. In `receive(m_propose)`, the message is not DECIDE, and its round is less than the current round, so the code does not stash it. It is discarded. `stash_size` limits each `receive()` call to processing only the messages that were already in the stash at function entry. That matters because the function may re-stash mismatched messages; without `stash_size`, it could keep popping and re-adding the same future-round messages forever.

**(d)** In round 2, leader 2 collects PREPAREs. Server 2 reports `(red,1)`, server 0 reports `(red,0)`, and server 1 reports `(blue,0)`. The highest `color_round` is 1 from server 2, so leader 2 must propose red. That is safe because round 1 already had red accepted by at least one server with freshest metadata, and the quorum intersection argument says later leaders must preserve that value.

**(e)** A safety failure needs more than one timeout; it needs two overlapping rounds to each gather a majority of true ACKs for different colors. One concrete sequence is:

1. Round 1 leader proposes red.
2. Servers 0 and 2 accept red; one of them delays DECIDE dissemination.
3. Another server times out and moves to a later round before learning that red was already the committed candidate.
4. Because of adversarial delays, the later leader gathers a majority whose freshest visible metadata does not correctly force red, and it proposes blue.
5. That later round gets a majority of true ACKs for blue.
6. One server eventually sends `DECIDE(red)` to Nancy and another later sends `DECIDE(blue)`.

In the correct implementation, the `color_round_` invariant prevents step 4. In a timing-based broken variant, the race is manufactured by making failures and cross-round message arrival line up badly enough that two incompatible decision paths complete.

---

## Question 3 — Coroutines, Events, and the Simulated Event Loop

**The entire pset2 simulation runs on a single OS thread, yet N+1 "servers" run concurrently. Explain how this is possible, walking through the cotamer library machinery.**

**(a)** Explain what a C++20 coroutine is. What happens to local variables when a coroutine executes `co_await expr`? Where are they stored? Why is this called "a closure on the heap"? Contrast with what happens to local variables in a regular function and in an OS thread.

**(b)** Walk through what happens mechanically when `server::consensus()` executes:
```cpp
co_await net_.link(id_, leader).send(prepare_message(round_, color_, color_round_));
```
What does `channel::send()` do? When does `consensus()` resume? What other coroutines might run while `consensus()` is suspended?

**(c)** `cot::attempt(receive(m_propose), failure_detector(leader))` races two tasks. Explain what `attempt()` does when: (i) `receive(m_propose)` completes first; (ii) the stopper event fires first. What is returned in each case? What happens to the "losing" task?

**(d)** Explain `cot::event`. What is the difference between `triggered()`, `empty()`, and `idle()`? In Nancy's code:
```cpp
cot::event stopper;
while (!stopper.triggered()) {
    auto m = co_await cot::attempt(my_port.receive(), stopper);
    if (!m) break;
    ...
    if (received > N/2 && stopper.empty()) {
        stopper = cot::after(10s);
    }
}
```
Walk through this loop for a run where 2 out of 3 servers send DECIDE. When exactly does `stopper` get assigned? When does the loop exit?

**(e)** `cot::loop()` advances simulated time. Explain: what does "simulated time" mean? How can 15 minutes of virtual time pass in milliseconds of real time? What is the cotamer event loop doing when no coroutine is ready to run? How does this relate to `epoll` on a real server?

### Answer

**(a)** A C++20 coroutine is a function that the compiler transforms into a resumable state machine. When it executes `co_await`, its local variables and continuation state are stored in a coroutine frame, typically heap-allocated, so the function can suspend and later resume exactly where it left off. That is why people call it "a closure on the heap." In a regular function, locals live on the current call stack frame and disappear on return. In an OS thread, each thread has its own stack, but the thread blocks the OS scheduler rather than cooperatively suspending.

**(b)** `net_.link(id_, leader)` returns the `channel<message>` object for that directed edge, creating it if needed. `channel::send()` logs if verbose, computes a delivery delay, starts a detached `send_after(delay, msg)` coroutine that will enqueue the message later, then itself waits only `send_delay_` before finishing. `consensus()` resumes after that `send_delay_` expires, not when the message is delivered. While it is suspended, any other ready coroutine can run: other servers' `consensus()` tasks, the detached delivery task, or Nancy.

**(c)** `cot::attempt(receive(m_propose), failure_detector(leader))` races the receive task against the timeout event. If `receive(m_propose)` finishes first, `attempt()` returns `std::optional<message>` containing the PROPOSE, and the timeout path is ignored. If the failure detector fires first, `attempt()` returns `std::nullopt`, meaning the server timed out waiting for the leader. The losing task is cancelled so it does not later wake up and mutate state after the race is already resolved.

**(d)** `cot::event` is a one-shot signal. `triggered()` means the event has already fired. `idle()` means it currently has no listeners. `empty()` is used as "not yet armed in a useful way" here; in Nancy's pattern it is true before she assigns `stopper = cot::after(10s)`. In the loop, `stopper` starts empty/untriggered. Nancy keeps racing `my_port.receive()` against it. After she has received `> N/2` DECIDEs, she assigns `stopper = cot::after(10s)`. From then on, either another DECIDE arrives first, or 10 simulated seconds elapse and the stopper fires. The loop exits when `attempt()` returns `nullopt` because the stopper won, or immediately on a detected error.

**(e)** Simulated time means the clock seen by the program is controlled by cotamer, not by the wall clock. Fifteen minutes of virtual time can pass in milliseconds of real time because the loop does not sleep; it jumps directly from one pending timer to the next. When no coroutine is runnable, cotamer advances `now()` to the earliest scheduled timer, fires that event, and resumes any awakened coroutines. This is analogous to a real event loop waiting in `epoll` for the next readiness event, except cotamer controls the clock and can fast-forward instantly.

---

## Question 4 — The Broken Variants: Safety vs. Liveness

**For each broken variant below, explain: (1) exactly what code change was made, (2) the mechanism by which it breaks consensus, and (3) whether it violates safety or liveness (or both). Then answer the cross-cutting questions.**

**(a) `pset2/drop_retransmission`**: The original code has every server that learns DECIDE rebroadcast it to all peers. The broken version: only the original deciding server rebroadcasts to all; other servers only forward DECIDE to Nancy. Explain precisely why this breaks consensus. Give a concrete scenario with N=9 where Nancy reports failure. Is this a safety or liveness violation?

**(b) `pset2/internal_state`**: The code change deleted `color_round_ = round_` from the PROPOSE handler, keeping `color_ = maybe_propose->color`. A classmate says: "The leader already tracks freshness from the prepare messages — updating color_round_ is redundant." Explain why this is wrong. Give a concrete 3-server scenario across two rounds where a stale `color_round_` causes the wrong value to be decided. Is this a safety or liveness violation?

**(c) `pset2/disable_failure`**: The failure detector returns `cot::after(15min)` with 10% probability instead of `cot::after(1500ms)`. Explain why this breaks consensus. Why did you need to increase the number of servers to make failures appear reliably? What does increasing N do to the probability of hitting an adversarial configuration?

**(d)** All seven broken variants were found by running `build/ctconsensus -R N` and looking for a failing seed. Explain what a "seed" is in this context, why a failing seed is valuable, and what the `-R` flag does. Why is `std::mt19937_64` used instead of `std::rand()`? What property of `mt19937_64` makes the failing seed reproducible?

**(e)** Some variants violate safety (agreement) and some violate liveness (termination). For a safety violation, Nancy prints `*** CONSENSUS ERROR! ***` immediately upon receiving two conflicting DECIDE messages. For a liveness violation, she prints `*** ERROR! *** 15 minutes of virtual time without consensus`. Explain: can a single broken variant violate BOTH? Give a specific scenario for one of the variants where you could see both kinds of failures depending on the seed.

### Answer

**(a)** In `drop_retransmission`, the deciding leader still sends DECIDE to everyone, but followers that later learn DECIDE no longer flood it onward; they only tell Nancy. That breaks the "epidemic" dissemination property. With `N=9`, suppose leader 1 decides red and its DECIDE reaches only servers 2, 3, and Nancy before leader 1 crashes. Servers 2 and 3 inform Nancy, but they do not forward DECIDE to servers 4 through 8. Those servers never learn the decision and keep running rounds forever. Nancy sees too few DECIDEs and eventually reports failure. This is a liveness violation, not a safety violation.

**(b)** Deleting `color_round_ = round_` is not redundant because `color_round_` is the metadata that tells future leaders how recent a value is. Example with `N=3`: round 1 leader 1 proposes red and servers 1 and 2 accept it, but they keep `color_round_=0`. Later, round 3 leader 0 collects PREPAREs that all appear to have freshness 0, so it may propose its own blue even though red had already been accepted by a majority. That can lead to red being decided by one quorum and blue by another. This is a safety violation.

**(c)** In `disable_failure`, some servers effectively never suspect a dead or slow leader because their timeout becomes 15 minutes. Those servers can stay stuck in an old round while others move on. With small `N`, the unstuck servers may still form a majority, so failures are rarer. Increasing `N` raises the chance that at least one server per round has a broken detector and that enough servers are misaligned to block quorum formation. So larger `N` makes the adversarial configuration much more likely and exposes the liveness bug more reliably.

**(d)** A seed is the initial value used to initialize the simulator's `std::mt19937_64` random generator. Since all random choices come from that generator, the seed completely determines the run's delays, coin flips, and initial colors. A failing seed is valuable because it is a reproducible counterexample. The `-R` flag runs many seeds in sequence, searching for one that fails. `mt19937_64` is used instead of `std::rand()` because it has a well-defined deterministic state evolution and a much better-quality, much larger state space, so replaying the same seed reproduces the same execution.

**(e)** Yes. A single broken variant can in principle show both, depending on the schedule. For example, `internal_state` can produce a safety violation when stale freshness metadata allows two different colors to be decided in different rounds. But on other seeds, the same broken code can also get stuck in repeated failed rounds before any conflicting DECIDE reaches Nancy, so Nancy times out instead. Safety and liveness are different properties; one bug can damage both under different interleavings.

---

## Question 5 — The Network Simulator and Its Abstractions

**`netsim.hh` simulates a network with three types: `channel<T>`, `port<T>`, and `network<T>`. Explain the design and walk through the lifecycle of a single message.**

**(a)** A server calls `co_await net_.link(src, dst).send(msg)`. Trace every step: what does `net_.link(src, dst)` return? What does `channel::send()` do with `send_delay_` and `link_delay_`? When does the message actually appear in the destination's queue? When does the sender's `co_await` return? Draw a timeline showing the sender coroutine, the delivery coroutine, and the receiver coroutine.

**(b)** Explain `link_delay_` vs. `send_delay_`. Why are they different values (20ms vs. 1ms)? What real-world network property does each model? Can multiple messages be in-flight on the same link simultaneously? Walk through what happens if Server 0 sends five messages to Server 1 in rapid succession.

**(c)** When a channel is `fail()`ed, `send()` still waits `send_delay_` before returning. Why? What would go wrong if the failed `send()` returned immediately (with zero delay)? (Hint: think about what the sending server's event loop would do.)

**(d)** `try_one_seed()` calls `net.clear()` then `cot::reset()`. Explain why this specific order is required. What does `net.clear()` do to any coroutines currently `co_await`-ing on a `port::receive()`? What does the `port` destructor do and why? What happens if you call `cot::reset()` first?

**(e)** The `pset2/server_failure` branch adds lazy crash simulation. Explain the lazy initialization pattern: when is a server's fate decided? Where is the state stored? What does `source_failed(src)` check and what does it do when the crash time is reached? Why is this done inside `channel::send()` rather than as a separate scheduled event?

### Answer

**(a)** `net_.link(src, dst)` returns the unique `channel<T>` object for that directed link, creating it on first use. `channel::send(msg)` computes a delivery delay from `link_delay_` plus jitter, launches a detached `send_after(delay, msg)` coroutine, and then waits only `send_delay_` before returning to the sender. The message enters the destination port's queue only when `send_after()` wakes up after the full link delay and pushes it into `to_port_.messageq_`, then triggers the receiver event. So the sender resumes after about 1ms simulated time, while the receiver gets the message after about 20ms plus jitter.

```text
sender consensus:   call send ----wait send_delay---- resume
delivery task:                 start ----wait link_delay---- enqueue/trigger
receiver task:                 blocked on receive ---------- wake, dequeue, return
```

**(b)** `send_delay_` models how long the sender is occupied initiating the send; `link_delay_` models the network transit time before arrival. They are different because sending a packet should not stall the sender for the full end-to-end latency. Yes, multiple messages can be in flight simultaneously because each `send()` spawns its own detached `send_after()`. If server 0 sends five messages quickly to server 1, it pays roughly 1ms of sender delay per send, while five delivery coroutines race independently and enqueue their messages later.

**(c)** Even on a failed link, `send()` still waits `send_delay_` so the sender's behavior remains physically plausible. If failed sends returned instantly, a server in a bad state could spin through its loop with effectively zero cost, generating absurd message rates and round churn that the normal timing model never intended. Keeping the sender-side cost preserves pacing even when packets are dropped.

**(d)** `net.clear()` must come first because destroying ports triggers their `receiver_event_`, which wakes any coroutines blocked in `port::receive()` so cleanup can finish safely. After the network objects are gone, `cot::reset()` can clear the driver, timers, and suspended coroutines. If you called `cot::reset()` first, you could leave network-owned awaiters and events in an inconsistent state, because the ports had not yet had a chance to wake their blocked receivers and unwind.

**(e)** In the lazy crash design, a server's fate is decided the first time `source_failed(src)` is consulted during one of its sends. The state is stored in `network<T>` maps such as crash time and "already failed" status keyed by source ID. `source_failed(src)` checks whether this source already has an assigned crash time; if not, it samples one. If simulated time has reached that crash time, it marks the source failed and calls `fail()` on all outgoing links from that source. Doing this inside `channel::send()` is convenient because crashes only matter when a server is about to transmit; there is no need to schedule and manage a separate global crash event for idle servers.

---

## Question 6 — Design Reasoning and What-If Scenarios

**Answer each of the following scenario questions. Each requires you to reason about the CT algorithm and predict what changes.**

**(a)** You change the leader assignment from `round % N` to always be server 0 (`leader = 0`). Describe how this changes the algorithm's behavior. Does it remain safe? Is it still live? What happens if server 0 crashes?

**(b)** You change the quorum threshold from `> N/2` to `>= N` (require all N servers to respond). Is the algorithm still safe? Is it still live? Give a concrete example where this change causes the algorithm to hang forever, even with no crashes.

**(c)** The `receive()` function discards messages from past rounds (`m.round < round_`). What if instead of discarding them you processed them (treated them as valid for the current round)? Would the algorithm remain safe? Give a concrete scenario where accepting old-round messages causes two servers to decide different values.

**(d)** `cot::after(10ms)` appears at the end of each failed round as a cooldown. What happens if you remove it? Describe the resulting behavior in terms of message rates and simulated time. Under the `pset2/disable_failure` broken variant, why would removing the cooldown make failures appear much faster?

**(e)** Nancy requires `received > N/2` DECIDE messages before approving. Suppose you change this to `received >= 1` (approve on the first DECIDE). What real safety guarantee does Nancy lose? Give a concrete scenario where she would incorrectly approve a run that actually had a safety violation.

### Answer

**(a)** If `leader = 0` in every round, the protocol keeps the same safety rule for value selection, so it remains safe as long as server 0 keeps participating correctly. But it is no longer live under crash failures. Round numbers still increase, yet every round sends PREPARE to the same crashed leader, no leader ever gathers a majority, and no round can complete. Rotating leaders is what gives CT a chance to recover from a failed leader.

**(b)** Requiring `>= N` responses preserves safety because it is stricter than majority, but it destroys liveness. One delayed response is enough to block the round forever. Even with no crashes, server 0 could wait for all 3 ACKs, servers 1 and 2 could reply immediately, and server 0's own receive path could be delayed in the simulator long enough that everyone times out and moves on. Under `>= N`, every round needs perfect synchrony, which the simulator does not provide.

**(c)** Processing old-round messages as if they belonged to the current round is unsafe. Example with `N=3`: round 1 leader 1 sends `PROPOSE(1, red)` to server 2, which accepts red, but server 0 times out and moves to round 2 where leader 2 proposes blue. If server 0 in round 2 later treats delayed `ACK(1,true)` or `PROPOSE(1,red)` traffic as valid for round 2, it can count evidence for the wrong round and decide red while round 2 decides blue. The round field is what prevents cross-round contamination.

**(d)** Without the 10ms cooldown, a failed round immediately starts the next one. That causes a tight retry loop: more PREPAREs, more timeouts, more queued stale messages, and much less simulated time spent idling. In `disable_failure`, some servers wait 15 virtual minutes for a dead leader. If the others can spin through rounds with no pause, they generate conflicting future-round traffic much faster, so the broken behavior is exposed after far fewer simulated events.

**(e)** Nancy would lose the agreement check over a quorum. Approving after one DECIDE only proves that one server thinks it decided something. It does not prove that a majority decided that same value. Concrete bad case: in `internal_state`, one server sends `DECIDE(red)` to Nancy early, so Nancy approves immediately; later another majority decides blue and more `DECIDE(blue)` messages arrive. The run had a safety violation, but Nancy already certified it because she stopped after the first DECIDE.

---

## Question 7 — Reasoning About Safety Across Rounds

**This question asks you to trace the CT safety invariant across multiple rounds and explain why it never breaks in a correct implementation.**

**(a)** State the CT safety invariant precisely: what property does `color_round_` guarantee that ensures a committed value is never overridden? Suppose value V was accepted by a majority in round R (i.e., >N/2 servers have `color_ = V` and `color_round_ = R`). Prove that any leader in round R+1 or later will also propose V. Walk through every step of the proof using the quorum intersection argument.

**(b)** Consider N=5 servers. In round 3, servers {0, 1, 2} send `ACK(true)` for color "red", and servers {3, 4} send `ACK(false)`. The leader (server 3) receives >N/2 true ACKs and decides "red". Draw the exact state of each server's `(color_, color_round_)` pair immediately after round 3 completes, before any DECIDE messages are delivered. Now suppose round 4 is needed (leader crashes before broadcasting DECIDE). Walk through round 4's PREPARE phase: what does the round 4 leader see, and what does it propose?

**(c)** The `receive()` function stashes messages from future rounds but discards messages from past rounds. Why is discarding past-round messages safe? Give a formal argument: if a server is in round R and receives a message from round R-2, why can that message never affect the outcome of round R or any future round?

**(d)** Two servers, X and Y, are in different rounds simultaneously — X is in round 3 and Y is in round 5. Is this possible in correct CT? If yes, explain how. If a message from round 3 (e.g., an ACK) arrives at Y who is in round 5, what does Y do with it? What if it's a DECIDE message from round 3?

**(e)** The `pset2/internal_state` branch deleted `color_round_ = round_` after receiving a PROPOSE. Construct a minimal concrete example (specify N, server IDs, initial colors, exact message sequence) showing how this deletion leads to two servers deciding different values. Identify the exact round and the exact moment the invariant breaks.

### Answer

**(a)** The invariant is: if a value `V` was accepted in round `R` by a majority, then every later leader that reaches Phase 2 must learn `V` from at least one server with `color_round_ >= R`, and therefore must propose `V`. Proof: any later leader collects `> N/2` PREPARE responses. The old accepting set also had `> N/2` members. Two strict majorities intersect, so at least one server appears in both sets. That server reports `(color_=V, color_round_=R)` or some even later round carrying the same preserved value. Since the leader picks the color with highest `color_round_`, it cannot legally switch away from `V`.

**(b)** Immediately after round 3 completes, servers `{0,1,2}` have `(red,3)` because they ACKed the round-3 PROPOSE. Servers `{3,4}` can still have older local state, for example `(blue,2)` or whatever they held before, because `ACK(false)` means they did not adopt the proposal. If leader 3 crashes before broadcasting DECIDE, round 4's leader gathers a majority of PREPAREs. Any majority intersects `{0,1,2}`, so the leader sees at least one `color_round=3` carrying red. Since 3 is the maximum round seen, round 4 must propose red again.

**(c)** Discarding past-round messages is safe because a server in round `R` has already either completed or abandoned round `R-2`. No message from round `R-2` can create new evidence stronger than what later rounds already require. A stale PROPOSE cannot be accepted because the server has advanced; a stale ACK cannot help any current leader because its round number is too small; a stale PREPARE cannot change the current round's leader state. The message is strictly dominated by later-round state, so discarding it preserves safety.

**(d)** Yes. Different servers can be in different rounds because timeouts are local and messages are delayed. If X is in round 3 and Y is in round 5, then when Y receives a non-DECIDE round-3 message, `receive()` treats it as a past-round message and discards it. If Y receives a `DECIDE` from round 3, the code processes DECIDE before checking rounds, so Y decides immediately. That is safe because DECIDE means some round already finished; once a correct server learns the decision, it should stop participating and rebroadcast DECIDE.

**(e)** Minimal broken example with `N=3`. Initial colors: server 0 = blue, server 1 = red, server 2 = red.

1. Round 1 leader is server 1.
2. Server 1 collects a majority and sends `PROPOSE(1, red)`.
3. Servers 1 and 2 receive it and set `color_=red`. In the broken branch they do **not** set `color_round_=1`; both still advertise `color_round_=0`.
4. Server 1 gets two true ACKs and decides red, but its DECIDE to server 0 is delayed.
5. Server 0 times out into round 2, then round 3. Round 3 leader is server 0.
6. Server 0 gathers PREPAREs from itself and one of `{1,2}`. Because the metadata was not updated, both reports can still look like `color_round_=0`.
7. Seeing no higher-round accepted value, leader 0 is free to keep blue and send `PROPOSE(3, blue)`.
8. Server 0 and one other server ACK blue, so server 0 decides blue.

The invariant breaks at step 3: a server accepted red in round 1, but failed to record `color_round_=1`. That hides the committed-round evidence from future leaders.

---

## Question 8 — Simulated Time and Reproducibility

**The pset2 simulation runs entirely in simulated time on a single thread. Explain how this design enables reproducible testing of distributed systems bugs that would be nearly impossible to reproduce in a real system.**

**(a)** Explain what `cot::now()` returns and how it differs from `std::chrono::steady_clock::now()`. When does simulated time advance? What does the cotamer event loop do when all coroutines are suspended waiting for timers? Walk through exactly what happens when the loop has three pending timers at t=100ms, t=200ms, and t=500ms, and all coroutines are currently suspended.

**(b)** `std::mt19937_64` is seeded once per run via `net.randomness().seed(seed)`. Every call to `net.exponential()`, `net.uniform()`, `coin_flip()`, etc. draws from this single RNG in a deterministic order. Why is a single shared RNG better than multiple independent RNGs (one per server) for reproducibility? What could go wrong if each server had its own RNG seeded separately?

**(c)** A real distributed system might use actual TCP sockets and real wall-clock timers. Explain why the same consensus bug that appears in pset2 with seed `S` might be impossible to reproduce in a real system. What are the three sources of non-determinism in a real system that pset2 eliminates? For each, explain how pset2 removes it.

**(d)** `try_one_seed()` runs the entire simulation — creates servers, runs consensus, and returns — in a loop for `-R COUNT` seeds. Between runs, `net.clear()` and `cot::reset()` are called. Explain what each clears and why both are necessary. If you forgot `cot::reset()` between runs, what would you observe? If you forgot `net.clear()`, what would you observe?

**(e)** The `-R 100000` flag tests 100,000 random seeds. A correct CT implementation passes all of them. A broken implementation (e.g., `pset2/internal_state`) fails on some. From a testing theory perspective, what does passing 100,000 seeds prove? What does it NOT prove? Why is finding a single failing seed more informative than passing 99,999 seeds? How does this relate to the difference between testing and formal verification?

### Answer

**(a)** `cot::now()` returns the simulated clock, not wall-clock time. It only advances when the cotamer driver runs events. If every coroutine is suspended on timers, the loop jumps directly to the earliest pending timer, fires it, resumes the awakened coroutine(s), and repeats. With timers at 100ms, 200ms, and 500ms, the loop jumps to 100ms, fires that event, runs any newly ready work, then jumps to 200ms, then to 500ms. It does not sleep in real time between them.

**(b)** A single shared RNG makes the whole execution one deterministic stream of random choices. For a fixed seed, the same code path consumes the same draws in the same order, so message delays, color choices, and failures repeat exactly. If each server had its own RNG, then changing scheduling or which server executed first could change which generator was consumed when, so the same nominal seed could produce different global executions.

**(c)** In a real deployment the same bug may be impossible to replay because three big nondeterministic sources interfere: OS scheduling, real network timing, and external clock/timer behavior. Pset2 removes OS scheduling nondeterminism by using one thread and one event loop, removes network nondeterminism by drawing all delays from the seeded simulator, and removes wall-clock nondeterminism by advancing simulated time only through the event loop. That makes a seed replayable.

**(d)** `net.clear()` removes ports, channels, queued messages, and any simulator-specific state like crash schedules or locations. `cot::reset()` clears the global coroutine driver: ready queues, timers, and suspended tasks. If you forget `cot::reset()`, timers or suspended coroutines from the previous run can wake up in the next seed and corrupt it. If you forget `net.clear()`, stale messages and link state leak across runs, so later seeds are no longer independent.

**(e)** Passing 100,000 seeds is strong evidence that the implementation is robust against many sampled schedules, but it does not prove correctness for all schedules. Testing samples executions; formal verification reasons over the whole state space. One failing seed is more informative than 99,999 passing seeds because it is a concrete counterexample: it proves the implementation is not correct and gives a reproducible trace to debug.

---

## Question 9 — Comparing the Seven Broken Variants

**You implemented seven broken versions of CT consensus across different branches. This question asks you to compare them systematically.**

**(a)** Fill in the following table for each variant. For each: state whether the bug is in `netsim.hh` (network layer) or `ctconsensus.cc` (algorithm layer), whether it causes a safety violation or liveness violation (or both), and what the minimum N is where failures reliably appear.

| Variant | Location | Violation type | Min N for reliable failure |
|---------|----------|---------------|---------------------------|
| `jitter_impl` | | | |
| `server_failure` | | | |
| `computation_delay` | | | |
| `tiktok` | | | |
| `disable_failure` | | | |
| `drop_retransmission` | | | |
| `internal_state` | | | |

**(b)** Three of the seven variants introduce bugs at the **network simulation layer** (`netsim.hh`) rather than in the consensus algorithm itself. Explain why this is interesting from a systems testing perspective. What does it mean that a correct CT algorithm can still fail consensus when the network behaves adversarially? What assumptions does CT make about the network that these variants violate?

**(c)** The `jitter_impl` and `computation_delay` variants both introduce random delays but at different points: `jitter_impl` delays message *delivery*, `computation_delay` delays message *processing* (inside `receive()`). Are these semantically equivalent from CT's perspective? Give a scenario where one causes a failure but the other doesn't for the same seed.

**(d)** The `tiktok` variant assigns servers to geographic locations (continents) and uses realistic inter-continent RTTs (150–200ms). The base failure detector timeout is 1500ms. Calculate: with a US–Asia RTT of 200ms and the 1500ms timeout, how many round-trips can fit before the timeout fires? At what mean link delay does the failure detector become unreliable (fires before a message can arrive)? How does this relate to the "sweet spot" you found in `jitter_impl`?

**(e)** The `drop_retransmission` variant is a liveness violation but might look like a "reasonable optimization" to a developer unfamiliar with the protocol. Write a short explanation (as if to that developer) of why the full DECIDE rebroadcast is necessary — not redundant — for the CT protocol's liveness guarantee. Use a concrete scenario with N=9 and a leader that crashes right after deciding.

### Answer

**(a)**

| Variant | Location | Violation type | Min N for reliable failure |
|---------|----------|---------------|---------------------------|
| `jitter_impl` | `netsim.hh` | safety | 3 |
| `server_failure` | `netsim.hh` | liveness | 3 |
| `computation_delay` | `netsim.hh` | liveness | 3 |
| `tiktok` | `netsim.hh` + `ctconsensus.cc` (`N=500`) | liveness in practice | 500 |
| `disable_failure` | `ctconsensus_disable_failure.cc` | liveness | 100 |
| `drop_retransmission` | `ctconsensus_drop.cc` | liveness | 9 |
| `internal_state` | `ctconsensus.cc` | safety | 100 |

**(b)** This is interesting because it shows that consensus bugs are not only "algorithm code is wrong." A correct-looking CT implementation can still fail if the environment violates the timing and delivery assumptions the protocol expects. CT assumes eventual communication, bounded enough delays relative to the failure detector, and nodes that either participate or crash cleanly. The `netsim.hh` variants break those assumptions from below the algorithm layer.

**(c)** They are not equivalent. Delivery delay postpones when the message enters the receiver's queue; computation delay postpones when an already-delivered message is returned from `port::receive()`. A failure can occur in `jitter_impl` when a PROPOSE arrives so late that the follower times out before the message is even queued. The same seed under only computation delay may still queue the PROPOSE before the timeout, so `receive(m_propose)` can win the race and the round succeeds.

**(d)** A full successful round needs four one-way traversals along the critical path: PREPARE, reply/PROMISE, PROPOSE, ACK. With a 200ms US-Asia RTT, one-way latency is about 100ms, so about 15 such one-way trips fit inside 1500ms in the idealized no-queueing case. The failure detector becomes unreliable once the effective one-way delay plus processing and jitter pushes a round close to or beyond 1500ms. That is the same sweet-spot idea as `jitter_impl`: once timing noise becomes comparable to the timeout margin, false suspicions dominate.

**(e)** The rebroadcast is not redundant because DECIDE dissemination is itself part of liveness. With `N=9`, suppose leader 1 gets 5 true ACKs for red, decides, sends DECIDE to only two followers, and then crashes. In the correct protocol, those two followers rebroadcast DECIDE to everyone else, so the decision still floods the system and Nancy gets a quorum. In the optimized version, the dissemination tree has depth 1. Anyone who missed the leader's original DECIDE never learns the decision, keeps running later rounds, and Nancy may never see 5 matching DECIDEs.

---

## Question 10 — The `receive()` Function: Stashing, Discarding, and Phase Transitions

**`receive()` is the most complex function in `ctconsensus.cc`. Walk through its behavior for every case it handles.**

**(a)** `receive()` is called for every incoming message. Before matching on type, it checks `m.round` against `round_`. Enumerate all three cases: `m.round < round_`, `m.round == round_`, `m.round > round_`. For each case, state exactly what `receive()` does (process, discard, or stash) and justify why. Give a concrete scenario (specify server IDs, round numbers, message type) where stashing a future-round message is essential for correctness.

**(b)** When a server advances from round R to round R+1, stashed messages from round R+1 are replayed. Walk through this replay mechanism: what data structure holds stashed messages, how are they replayed (all at once? one at a time?), and what happens if a stashed PROPOSE from round R+1 arrives at a server that just entered round R+1 but hasn't sent its own PREPARE yet? Is this safe?

**(c)** The PREPARE handler in `receive()` is only valid when the current server is the leader. What does a non-leader server do when it receives a PREPARE message? (It should never happen in a correct run, but what does your code do?) What about receiving a PROMISE when you are not the leader — could this happen legitimately due to a delayed message from a previous round?

**(d)** Walk through the exact state transitions a follower server goes through during one successful round: what is its `phase_` at the start of the round, after receiving PREPARE, after sending PROMISE, after receiving PROPOSE, after sending ACK, and after receiving DECIDE? What field in the message triggers each transition?

**(e)** Consider a scenario where Server 1 is stuck in round 2 (waiting for PROPOSE from the round 2 leader) when the round 2 leader crashes. The failure detector fires and Server 1 increments to round 3. Now the delayed PROPOSE from round 2 arrives. Trace the execution of `receive()` for this message step by step: what is `m.round`, what is `round_`, which branch does `receive()` take, and what happens to the message? Does this ever cause a problem for round 3?

### Answer

**(a)** There are three round comparisons.

- `m.round < round_`: discard it, unless it is `DECIDE` because DECIDE is handled first and always causes immediate decision.
- `m.round == round_`: if the type matches the `receive(mt)` caller, process and return it; otherwise stash it for later in the same round.
- `m.round > round_`: stash it, because it may become relevant after this server advances.

Future-round stashing is essential. Example: server 2 times out into round 3 slightly before server 1. Server 2, now leader, sends `PROPOSE(3, red)` to server 1 while server 1 is still finishing round 2. If server 1 discarded that message, then after it advances to round 3 it would miss the leader's proposal and unnecessarily fail the round.

**(b)** Stashed messages live in `stash_`, a `std::deque<message>`. On each `receive()` call, the function records the current `stash_size` and processes at most that many already-stashed messages before reading from the network again. That prevents endlessly reprocessing messages it just re-stashed. Replay is therefore one-at-a-time in FIFO order across subsequent `receive()` calls, not one big bulk flush. If a stashed round-`R+1` PROPOSE is sitting there when the server enters `R+1`, the next `receive(m_propose)` will consume it immediately. That is safe because the message was already tagged with the new current round.

**(c)** In this code, only the leader ever calls `receive(m_prepare)`. So if a non-leader physically receives a PREPARE packet, it is not processed immediately; it sits in the port queue until some later `receive()` call pops it, notices the type mismatch, and stashes or discards it. It should never matter in a correct run. The question's "PROMISE" corresponds here to the PREPARE payload sent to the leader. A delayed same-round PREPARE arriving at a non-leader is just junk for that server; a delayed past-round PREPARE is discarded once that server has advanced.

**(d)** A follower starts a round with no special follower-only phase variable; logically it is at the top of the loop, about to send PREPARE. After sending PREPARE, it waits in Phase 4 for either `PROPOSE(round_)` or failure detection. If it receives PROPOSE, the `m_propose` message triggers `color_ = proposed_color` and `color_round_ = round_`, then it sends `ACK(true)`. If the timeout fires first, it sends `ACK(false)` without changing color. After receiving DECIDE, the `m_decide` message sets `color_`, sets `decided_ = true`, and the server exits the loop into DECIDE rebroadcast.

**(e)** When the delayed message arrives, it is `m.type = m_propose`, `m.round = 2`, while the server now has `round_ = 3`. `receive()` first checks whether it is DECIDE; it is not. Then it sees `m.type != mt || m.round != round_`. Since `m.round < round_`, the `if (m.round >= round_) stash_.push_back(m);` test fails, so the message is discarded. That is exactly what should happen. A stale round-2 PROPOSE must not influence round 3.

---

## Question 11 — C++20 Coroutine Machinery and the cotamer Event Loop

**The pset2 simulation is single-threaded but runs N+1 logically concurrent entities. This question probes the C++20 coroutine mechanism and cotamer's scheduler at a deeper level.**

**(a)** When the compiler sees a function body containing `co_await` or `co_return`, it performs a transformation. Describe the output: what is the coroutine frame, where is it allocated, and what does it store? What is a coroutine handle (`std::coroutine_handle<>`) and how does it differ from a regular function pointer? When a coroutine is suspended, what is on the OS call stack?

**(b)** `co_await expr` desugars to a three-step protocol. Write out the three calls: `await_ready()`, `await_suspend(handle)`, and `await_resume()`. For a `port::receive()` that finds no message in the queue: which method returns what value, what does `await_suspend` do with the caller's coroutine handle, and where is that handle stored until a message arrives and the coroutine is resumed?

**(c)** The cotamer event loop in `cot::loop()` runs coroutines to completion or until they suspend, then picks the next runnable coroutine. Explain: what is the scheduler's data structure (ready queue? timer heap?)? When ALL N servers are suspended waiting for messages (no messages in-flight), what does `cot::loop()` do? How does simulated time advance in this state?

**(d)** `cot::attempt(A, stopper)` races two awaitables and returns the result of whichever completes first. The "loser" must be cancelled. Explain what cancellation means for a coroutine that is currently suspended in `co_await port::receive()`: does the coroutine's stack get unwound? Are C++ destructors called for its local variables? How does cotamer ensure the cancelled task doesn't later wake up and corrupt state?

**(e)** A classmate proposes replacing cotamer with actual OS threads: one `std::thread` per server. Explain why this breaks two of pset2's core goals: (1) **reproducibility** — why can the same seed produce different outcomes with threads, even if you seed each thread's RNG the same way? (2) **simulated time** — why can you not fast-forward 15 minutes of virtual time in milliseconds when using real `std::this_thread::sleep_for()`? For each, state what cotamer does that threads fundamentally cannot.

### Answer

**(a)** The compiler turns a coroutine into a state machine plus a coroutine frame. The frame is usually heap-allocated and stores the coroutine's locals, suspension point, promise object, and continuation information. A `std::coroutine_handle<>` is a typed pointer-like object that can resume or destroy that frame; it is not just a function pointer because it points to suspended state, not only code. When a coroutine is suspended, its execution state is in the frame, and nothing from that coroutine remains on the OS call stack.

**(b)** The `co_await` protocol is `await_ready()`, then if needed `await_suspend(handle)`, then later `await_resume()`. For `port::receive()` on an empty queue, the awaiter is not ready, so it suspends. `await_suspend` stores the caller's coroutine handle on the event/listener structure associated with `receiver_event_`. That handle stays there until some sender delivers a message, triggers the event, and the driver pushes the coroutine back onto the ready queue.

**(c)** Cotamer's scheduler has a ready queue (`ready_`), an asap queue (`asap_`), and a timer heap (`timed_`). If all servers are suspended and there are no messages in flight, `loop()` drains ready work, then jumps simulated time to the earliest timer in `timed_`, fires it, and resumes anything awakened by that event. That is how time advances while the system is idle.

**(d)** Cancellation means the losing task in `attempt()` is prevented from later affecting program state. Its coroutine frame eventually gets unwound and destroyed, so destructors for locals do run when the task is cleaned up. Cotamer avoids later corruption by clearing pending work and by arranging that the race winner is the only result observed by the caller; the cancelled `receive()` should not be allowed to resume and deliver a stale message into finished logic.

**(e)** Threads would break reproducibility because OS scheduling would become another nondeterministic input. Even with the same seeds, different thread interleavings would change when each thread consumes RNG draws and when each message is processed. Threads also break simulated time because `sleep_for(15min)` consumes real time. Cotamer avoids both problems by running one deterministic event loop and by advancing a virtual clock directly to the next event instead of waiting on wall-clock delays.

---

## Question 12 — Nancy's Verification Algorithm in Detail

**Nancy is the N+1th entity in the simulation. She receives DECIDE messages and determines whether consensus was achieved correctly. Walk through her logic completely.**

**(a)** Nancy's `consensus()` coroutine runs a loop receiving messages. She doesn't participate in the CT algorithm itself — she only observes. Walk through the exact sequence of events in a successful N=5 run: how many DECIDE messages does she expect to receive? From whom? In what order? At what point does she set a timer, and why does she wait 10 additional seconds after receiving a quorum rather than deciding immediately?

**(b)** Nancy checks two things about the DECIDE messages she receives: (1) all DECIDEs carry the same color, and (2) she received more than N/2 of them. Explain why both conditions are necessary and neither alone is sufficient. Give a concrete scenario where condition 1 holds but condition 2 fails. Give a concrete scenario where condition 2 holds but condition 1 fails (safety violation). What does Nancy print in each case?

**(c)** A DECIDE message can arrive at Nancy from any server that learned the decision, not just the original leader. Explain why this matters for liveness. In the `drop_retransmission` broken variant, what specific pattern of Nancy's incoming messages would cause her to fail even though a majority of servers actually decided correctly? Walk through the count she accumulates.

**(d)** Nancy's stopper event is set to `cot::after(10s)` once she has received `> N/2` DECIDEs. Walk through the exact cotamer mechanics: what is the state of `stopper` before that threshold, what does assigning `cot::after(10s)` do (what does it schedule in the event loop?), and how does `cot::attempt(my_port.receive(), stopper)` interact with the stopper once it's set? Why 10 seconds specifically — what is it long enough to catch?

**(e)** Nancy is seeded with the same `seed` as the network simulation. She does not use the RNG herself, but her behavior depends on it indirectly. Explain this indirect dependency: why does the same seed always produce the same sequence of DECIDE messages arriving at Nancy's port, even though message delivery times are random? If you changed `net.exponential()` to `net.uniform()` everywhere, would Nancy's behavior change for the same seed? Why or why not?

### Answer

**(a)** In a successful `N=5` run, Nancy may receive anywhere from 3 to 5 DECIDEs before she is confident, and eventually often all 5. They can come from the original deciding leader and from any followers that later learned DECIDE and rebroadcast it. She does not assume a fixed order; she processes them in arrival order. As soon as `received > N/2`, meaning at least 3 messages for `N=5`, she arms `stopper = cot::after(10s)`. She waits another 10 simulated seconds to catch any late conflicting DECIDE before approving.

**(b)** Condition 1 alone is insufficient because one or two matching DECIDEs do not prove a quorum decided. Condition 2 alone is insufficient because a quorum of DECIDEs with mixed colors is exactly a safety failure. If all observed DECIDEs are red but Nancy only gets 2 of them in `N=5`, she eventually prints an error for terminating before consensus. If she gets 3 DECIDEs but one is blue and two are red, she prints `*** CONSENSUS ERROR! ***` immediately.

**(c)** Allowing any server that learns DECIDE to notify Nancy is crucial because the original leader may crash or its messages may be delayed. In `drop_retransmission`, Nancy might receive only the original leader's DECIDE plus perhaps one follower's forwarded copy, while many other servers actually decided but never rebroadcast to peers, so some servers never learn DECIDE and never report to Nancy. Her count stalls below quorum and she times out.

**(d)** Before quorum, `stopper` is just an unarmed empty event. Assigning `cot::after(10s)` schedules a timer event 10 simulated seconds in the future. After that, each `cot::attempt(my_port.receive(), stopper)` races "another DECIDE arrived" against "the 10-second grace period ended." Ten seconds is not magic; it is just long enough, relative to the simulator's message delays, to allow late DECIDE messages to show up and expose conflicts.

**(e)** Nancy is deterministic because the network and servers are deterministic once seeded. The same seed produces the same random delays, so it produces the same message schedule, which in turn gives Nancy the same DECIDE arrival order. If you replaced `exponential()` with `uniform()`, then for the same numeric seed the actual delay samples would differ, so Nancy's observed schedule could change even though she does not draw randomness herself.

---

## Question 13 — Quorum Arithmetic and the Mathematics of Consensus

**The CT algorithm's safety and liveness both hinge on quorum sizes. This question asks you to reason about quorums mathematically and understand what happens at the boundaries.**

**(a)** CT uses a "strict majority" quorum: `> N/2`. For N=5, the quorum size is 3. Prove the quorum intersection property: if two quorums Q1 and Q2 each have `> N/2` members from a set of N servers, then `|Q1 ∩ Q2| >= 1`. Why is this intersection property the core of CT's safety argument — what does the overlapping server "know" that guarantees the new leader picks the right value?

**(b)** For each value of N from 3 to 9 (odd and even), compute: (1) the quorum size threshold (`> N/2`), (2) the maximum number of server failures tolerable while still forming a quorum, and (3) the minimum intersection size between two quorums. What happens at even N vs. odd N — is there any advantage to choosing odd N? Why does CT require at least N=3?

**(c)** CT tolerates at most `f < N/2` failures. If exactly `f` servers fail permanently during a run (they never send any messages), prove that liveness still holds: a quorum can still be formed. Now suppose `f + 1` servers fail. Construct a concrete scenario with N=5 and 3 failures where the algorithm hangs forever. What is the "waiting" server waiting for, and why will it never arrive?

**(d)** In the PREPARE phase, the leader waits for `> N/2` PROMISE messages. In the ACK phase, it waits for `> N/2` ACK messages. These are two separate quorum collections in the same round. Explain: must the same set of servers respond to both? If Server 2 sends a PROMISE but its ACK is delayed past the failure detector timeout, does the round succeed? Walk through the leader's logic in Phase 5 when it has received 3 out of 5 ACKs with one being `ack=false`.

**(e)** The `tiktok` variant effectively increases the "practical" minimum quorum time by using high-latency inter-continent links. The failure detector timeout is 1500ms and inter-continent RTT is 200ms. A full PREPARE→PROMISE→PROPOSE→ACK round trip requires how many one-way message traversals? Calculate the minimum round time under tiktok's link delays. At what link delay does a single round exceed the failure detector timeout, making it impossible for any round to ever succeed without triggering the failure detector?

### Answer

**(a)** If `|Q1| > N/2` and `|Q2| > N/2`, then `|Q1| + |Q2| > N`, so they cannot be disjoint inside a universe of size `N`. Therefore `|Q1 ∩ Q2| >= 1`. That shared server carries the latest accepted value/round information, which is exactly what forces later leaders to preserve a previously majority-accepted value.

**(b)** For `N = 3..9`, quorum sizes are:

- `N=3`: quorum 2, tolerate 1 failure, min intersection 1
- `N=4`: quorum 3, tolerate 1 failure, min intersection 2
- `N=5`: quorum 3, tolerate 2 failures, min intersection 1
- `N=6`: quorum 4, tolerate 2 failures, min intersection 2
- `N=7`: quorum 4, tolerate 3 failures, min intersection 1
- `N=8`: quorum 5, tolerate 3 failures, min intersection 2
- `N=9`: quorum 5, tolerate 4 failures, min intersection 1

Odd `N` is usually preferable because increasing from odd to even does not increase fault tolerance but does increase quorum size. CT needs at least `N=3` because with `N=1` there is no distributed problem and with `N=2` one failure destroys the possibility of majority progress.

**(c)** If `f < N/2`, then at least `N-f > N/2` servers remain alive, so a quorum still exists and some round can complete once a live leader is chosen. If `f+1` servers fail, quorum may be impossible. Example: `N=5`, servers 0,1,2 fail permanently. Only 3 and 4 remain. Quorum size is 3, so neither remaining leader can ever collect enough PREPAREs or ACKs. They wait for a third response that will never arrive.

**(d)** The PROMISE quorum and ACK quorum need not be the same set of servers; they just both must exceed `N/2`. If server 2 sends a PROMISE but its ACK is delayed too long, the round can still succeed if the leader gets enough true ACKs from some other majority. With 3 ACKs out of 5 and one is `ack=false`, the leader has only 2 successes. Since 2 is not greater than `N/2 = 2`, it does not decide.

**(e)** The critical path is 4 one-way traversals: PREPARE, PROMISE, PROPOSE, ACK. With 200ms RTT, one-way time is about 100ms, so the bare minimum is about 400ms before extra processing and jitter. A single round exceeds the 1500ms timeout once the effective one-way delay exceeds roughly 375ms on that critical path. Beyond that, the failure detector will fire before a clean round can finish.

---

## Question 14 — The PROMISE Message and Leader Selection Logic

**The PREPARE/PROMISE exchange is the most subtle part of CT. This question focuses on what the leader does with the PROMISE responses and why.**

**(a)** A PROMISE message carries `(round, color, color_round)`. The leader collects `> N/2` PROMISEs. Write out the leader's selection rule precisely: given a set of PROMISE messages `{(r, c_i, cr_i)}`, which color does the leader propose? If all `cr_i = 0`, what does the leader propose and why is this safe? If one server has `cr_i = 3` and the others have `cr_i = 0`, what does the leader propose?

**(b)** The rule "pick the color with the highest `color_round_`" ensures a committed value is preserved. But what if two servers in the quorum have the same highest `color_round_` but different colors? Is this possible in a correct CT implementation? Prove it cannot happen, or give a scenario where it does and explain what the leader does.

**(c)** After selecting its proposed color, the leader sends PROPOSE to all servers. A follower receiving PROPOSE in round R sets `color_ = proposed_color` and `color_round_ = R`. Explain why `color_round_` is set to `R` (the current round) rather than to the `color_round_` value that the leader selected from. What invariant does setting `color_round_ = R` establish? What would break if you set `color_round_ = max(cr_i)` instead (the `internal_state` bug)?

**(d)** Suppose the leader sends PROPOSE and then crashes before receiving any ACKs. The PROPOSE was delivered to servers {1, 2} but not {3, 4} (for N=5). Round R fails. Round R+1 begins with a new leader. Server 1 sends PROMISE with `(color=red, color_round=R)`. Server 3 sends PROMISE with `(color=blue, color_round=R-1)`. What does the round R+1 leader propose? Walk through the safety argument: why is proposing "red" safe even though the original PROPOSE was never ACKed?

**(e)** The leader waits for `> N/2` PROMISEs before proceeding to PROPOSE. A classmate suggests an optimization: "If the leader receives a PROMISE with `color_round > 0`, it already knows what to propose. Why wait for more PROMISEs?" Explain why this optimization is unsafe. Give a concrete scenario with N=5 where acting on a single PROMISE causes two leaders in different rounds to propose different values that both get decided.

### Answer

**(a)** The leader's rule is: among the `> N/2` received PROMISE/PREPARE messages, choose the color attached to the maximum `color_round`; if all `color_round`s are 0, keep the leader's current local color. If one server reports `color_round = 3` and all others report 0, the leader must propose that server's color because it is the freshest accepted value.

**(b)** In a correct implementation, two different colors cannot both legitimately appear with the same highest `color_round` inside a quorum if that round represented a majority-accepted value. If round `R` produced a majority acceptance of red, any later surviving report of round `R` must be red, because all servers that accepted in round `R` stored the leader's proposed color for that round. So a tie at the top with different colors would indicate broken state propagation.

**(c)** Followers set `color_round_ = R` because they are recording "I accepted this proposal in round R." That is the invariant later leaders rely on. If instead they left an older round number or reused `max(cr_i)`, then a later leader might not see that this follower accepted the current round's proposal, which is exactly the `internal_state` bug.

**(d)** The new leader proposes red, because `(red, R)` dominates `(blue, R-1)`. That is safe even if the original leader crashed before deciding, because acceptance in a newer round is exactly the freshest information a later leader must preserve. Safety is about preserving potentially committed values, not about whether the old leader survived to broadcast DECIDE.

**(e)** Acting on a single PROMISE is unsafe because one message does not give quorum intersection. In `N=5`, imagine round `R` had red accepted by servers `{0,1,2}`. A later leader hears early from server 3 only, with stale blue metadata, and immediately proposes blue before hearing from the red quorum intersection. Another later leader might hear early from server 1 and propose red. If both rush ahead and each later get a different majority under bad timing, safety breaks. Waiting for a majority of PROMISEs is what ensures the new leader's view intersects any earlier majority.

---

## Question 15 — Leader Rotation and Multi-Round Liveness

**CT assigns the leader of round R as server `R % N`. This question asks you to reason about why this schedule is sufficient for liveness and what happens across multiple failed rounds.**

**(a)** With N=4 servers and 2 consecutive failed rounds, identify the leaders of rounds 1, 2, 3, 4, 5. After round 2 fails (both leaders crash), round 3 begins. Explain: does a crashed leader from round 1 affect round 3 if it "comes back to life" mid-round? In your simulation, can a server restart — and if not, what does the simulation do instead?

**(b)** Prove that CT is live if at most `f < N/2` servers fail **permanently** and failures are eventually stable (no new failures after time T). Walk through the argument: starting from round T's leader, how many consecutive rounds can fail before a round must succeed? How does the round-robin schedule guarantee that a non-faulty server is eventually selected as leader?

**(c)** Consider a scenario with N=5 where servers {0, 1} crash before round 1, and server 2 crashes mid-round-2. Which servers are leaders of rounds 1, 2, 3, 4, 5? Which rounds succeed? In round 3 (leader = server 2, who is crashed), what happens? Walk through exactly what the surviving servers do while waiting for PROPOSE from server 2.

**(d)** Between each failed round your code inserts `co_await cot::after(10ms)` as a cooldown. Explain what happens without this cooldown: in a scenario where the failure detector fires in every round (because all links are slow), how fast do rounds cycle? What is the message rate in messages/second of simulated time? Why can this exhaust the simulation's message queue or cotamer event heap?

**(e)** In the `disable_failure` variant, 10% of failure detector calls return `cot::after(15min)` instead of `cot::after(1500ms)`. With N=3, the probability that a specific round has at least one server with a broken failure detector is roughly 27%. Explain why this causes a liveness violation rather than a safety violation. Then explain why with N=9, the probability that **every round** has at least one broken failure detector approaches 1 — making the algorithm almost certainly hang forever.

### Answer

**(a)** With `N=4`, leaders are `1, 2, 3, 0, 1` for rounds `1..5` because the code uses `round % N`. A crashed round-1 leader does not "come back to life" in this simulation. Servers do not restart. At most, delayed old messages from before the crash can still arrive, and those are handled by the normal round checks or by DECIDE processing.

**(b)** If failures stabilize after time `T` and fewer than half the servers are permanently dead, then at least one correct leader exists among the round-robin candidates. Since leaders rotate deterministically, after at most `N` more rounds some non-faulty server must become leader. That leader can communicate with a quorum of surviving servers, so one of those later rounds succeeds. Thus CT is live under eventual stability and `f < N/2`.

**(c)** For `N=5`, leaders are 1, 2, 3, 4, 0 in rounds 1 through 5. If 0 and 1 are already crashed, round 1 fails because leader 1 is dead. In round 2, leader 2 may begin but crash mid-round, so round 2 also fails. In round 3, leader 3 is alive, so the surviving servers 3 and 4 plus whichever third server is still available can continue only if a quorum exists; if only 3 and 4 remain, no round can succeed because quorum size is 3. While waiting in round 3, the survivors send PREPARE, then wait for PROPOSE from leader 3 or for their failure detector to fire if leader 3 were dead too.

**(d)** Without the 10ms cooldown, rounds churn immediately after each timeout. The system can then produce near-back-to-back PREPARE floods, timeouts, and future-round stash traffic. In simulated time that means a very high message rate concentrated into little idle time, which can grow message queues and timer structures much faster. The cooldown intentionally dampens this retry storm.

**(e)** `disable_failure` is a liveness bug because the problem is that some servers wait too long for the old leader and fail to advance; it does not directly authorize conflicting decisions. With `N=3`, one stuck server may still leave two aligned servers, enough for progress, so the run may still succeed. With larger `N`, the probability that each round has at least one badly delayed participant grows as `1 - 0.9^N`, so for `N=9` it is much higher. Repeated rounds with at least one misaligned server make it increasingly likely that no clean quorum ever forms, so the protocol hangs.

---

## Question 16 — The `server_failure` Branch: Crash Simulation

**The `server_failure` branch adds the ability for servers to crash mid-run. Explain the lazy crash design and its consequences for the algorithm.**

**(a)** Crashes are simulated "lazily": a server's crash time is not decided when the simulation starts, but when `source_failed(src)` is first called inside `channel::send()`. Explain what "lazy" means here. What is the alternative (eager initialization), and why is lazy initialization better for reproducibility? What does `source_failed()` store and where?

**(b)** When a server crashes at time T, messages it has already sent are still in-flight and will be delivered. Messages sent after T are dropped. Walk through the exact moment of the crash in `channel::send()`: what check occurs, what does `fail()` do to the channel, and what happens to messages currently queued in the channel's `port`? Are they discarded or delivered?

**(c)** A crashed server cannot send new messages but its port still exists. If another server sends it a message, what happens? Walk through `channel::send()` to a crashed server: does the message get delivered to the port's queue? Does the crashed server ever `co_await port::receive()` again? What does this mean for the sender — does `co_await channel::send()` block indefinitely?

**(d)** The `server_failure` branch crashes servers with probability p per round. For N=5, p=0.1, and 3 rounds needed for consensus: calculate the probability that at least 3 servers crash (causing a liveness failure). What value of p makes failures appear approximately once per 1000 seeds? How did you calibrate p in your implementation?

**(e)** A subtle bug in naive crash simulation: if server 0 crashes in round 1, but its PROPOSE message (sent before the crash) is still in-flight and arrives at followers in round 2, those followers process a round-1 PROPOSE while in round 2. Walk through `receive()` for this message: what is `m.round` vs `round_`? Is this safe? Now suppose the PROPOSE arrives while followers are still in round 1 (before the failure detector fires). Does the round succeed even though the leader is "crashed"?

### Answer

**(a)** "Lazy" means the crash outcome for source `src` is not sampled upfront for every server at simulation start. Instead, it is decided the first time that source attempts to send and `source_failed(src)` is consulted. The alternative is eager initialization, where all crash times are sampled immediately. Lazy initialization is nicer for reproducibility because only actually-used servers consume randomness. The state is stored in maps inside `network<T>`, keyed by source ID.

**(b)** On each send, the network checks whether `cot::now()` has passed the sampled crash time for that source. If so, it marks the source as failed and calls `fail()` on all outgoing links. Messages already handed to detached `send_after()` tasks stay in flight and are still delivered. Only later sends on failed outgoing links are dropped.

**(c)** A crashed server can still have a port object, so other servers may enqueue messages to it if their outgoing links to that destination are still healthy. But the crashed server's own coroutine is no longer making progress, so it may never call `receive()` again. For the sender, `co_await channel::send()` still completes after `send_delay_`; it does not block forever just because the destination is dead.

**(d)** The exact numeric probability depends on the branch's actual failure model, but the important point is threshold behavior: once enough servers crash that fewer than `> N/2` remain active, liveness fails. In the implementation, the probability was tuned empirically so failing seeds appeared often enough to find but not so often that every run failed immediately.

**(e)** If a round-1 PROPOSE arrives while the follower is already in round 2, then `m.round = 1` and `round_ = 2`, so `receive()` treats it as a past-round message and discards it. That is safe. If it arrives while the follower is still in round 1, then it is processed normally. In that case the follower may still ACK true and the round can succeed even though the leader crashes immediately afterward, because messages sent before the crash are still allowed to complete.

---

## Question 17 — Failure Detector Calibration: The Sweet Spot

**The failure detector timeout is a critical parameter. Too short and it fires spuriously; too long and recovery from real failures is slow. This question asks you to reason about calibration.**

**(a)** Define the "sweet spot" for the failure detector timeout given a link delay distribution. If link delays are exponential with mean 20ms, what is the 99th-percentile single-message delay? What is the 99th-percentile round-trip delay (PREPARE → PROMISE)? What timeout value ensures the failure detector fires spuriously less than 1% of the time per round, assuming the only delay is the PREPARE → PROMISE trip?

**(b)** The `jitter_impl` branch adds random extra delay with some distribution. You discovered a "sweet spot" where failures appear reliably. Explain what "sweet spot" means: what is the relationship between mean jitter, the failure detector timeout, and the probability that any given round trips the failure detector? Why does too little jitter cause zero failures (even with a broken variant) and too much jitter cause the failure detector to always fire (causing infinite round cycling without the specific interleaving needed)?

**(c)** A real failure detector (not simulated) faces the **FLP impossibility result**: in an asynchronous system, no failure detector can be both perfect (never accuses a live server) and complete (always eventually accuses a crashed server). Explain FLP informally. How does CT work around FLP? What property of CT's failure detector does your simulation actually rely on — perfect, eventually perfect, or something weaker?

**(d)** The `tiktok` variant assigns servers to continents with RTTs of 20ms (same continent), 100ms (US-Europe), and 200ms (US-Asia). With a 1500ms failure detector timeout and a full round requiring 4 one-way hops (PREPARE, PROMISE, PROPOSE, ACK), calculate: for a US-Asia leader communicating with a US-Europe follower, what is the minimum round time? At what RTT does the round time exceed the timeout? What does the algorithm do in this case — fail forever or eventually elect a close-by leader?

**(e)** You want to add adaptive failure detector timeouts: the timeout increases by 2x after each failed round (exponential backoff). Explain how this would change the behavior of the `jitter_impl` variant: would it find fewer failures, more failures, or the same? Would it change whether a safety violation is possible? Implement the change in pseudocode: what variable do you add to `ctconsensus.cc`, where do you reset it, and where do you double it?

### Answer

**(a)** For an exponential delay with mean 20ms, the 99th percentile is about `20ms * ln(100) ≈ 92ms`. A two-message round trip of independent exponentials has a larger 99th percentile, roughly on the order of a couple hundred milliseconds. The sweet spot for a timeout is therefore comfortably above normal round-trip delay but not so large that real failures take forever to detect. The current 1500ms timeout is far above the base 20ms setting.

**(b)** The sweet spot means the jitter is large enough to occasionally push some critical messages past the timeout boundary, but not so large that every round obviously times out. Too little jitter leaves the normal ordering intact, so bad interleavings almost never happen. Too much jitter makes timeouts constant and rounds collapse into generic liveness failure instead of the particular narrow race needed for interesting bugs.

**(c)** FLP informally says that in a fully asynchronous system with even one crash, no deterministic protocol can guarantee consensus termination in all executions. CT works around this by assuming extra information from a failure detector. The simulator is effectively relying on something like an eventually good timeout-based detector: not perfect in all schedules, but good enough in the intended regime to let some stable leader complete a round.

**(d)** With 4 one-way hops, a US-Asia style 200ms RTT means about 100ms one-way, so the minimum clean round is about 400ms plus overhead. The round exceeds 1500ms once effective one-way delay gets above about 375ms. In that case, leaders on very slow paths tend to fail spuriously; the protocol does not necessarily fail forever, because a later leader on a faster topological path may still succeed.

**(e)** Exponential backoff would likely produce fewer failures in `jitter_impl`, because after repeated timeouts the detector would become more forgiving. It would not fundamentally make safety violations impossible if the core algorithmic bug still existed, but it would reduce how often timing alone triggers them. Pseudocode:

```cpp
// add per-server state
cot::clock::duration fd_timeout_ = 1500ms;

cot::event failure_detector(int leader) {
    (void) leader;
    return cot::after(fd_timeout_);
}

// after successful PROPOSE receipt or successful decision path
fd_timeout_ = 1500ms;

// after a failed round, before ++round_ or immediately after
fd_timeout_ *= 2;
fd_timeout_ = std::min(fd_timeout_, 15min);
```

Reset it when a round succeeds or when a server receives a valid PROPOSE for its current round. Double it only on timeout-driven round failure.
