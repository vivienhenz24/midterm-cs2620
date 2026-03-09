# CS 262 — Class Concepts Midterm QA

Each question below is the kind of long-form question that could appear as the lecture-concepts or misc question on the midterm. Practice writing out full answers including diagrams.

---

## Question 1 — Safety, Liveness, and the Limits of Consensus

**A team is building a replicated database that must remain correct even if some servers crash. They come to you for help understanding what "correct" means and what guarantees are achievable.**

**(a)** Define **safety** and **liveness** precisely. For the replicated database, give one concrete example of a safety property and one concrete example of a liveness property. Explain why a safety violation can be detected in a finite trace but a liveness violation cannot.

**(b)** The FLP impossibility theorem says: in a purely asynchronous system, no deterministic consensus algorithm can guarantee both safety and termination even with one crash failure. Explain intuitively why this is true. What is the core difficulty — why can't you distinguish a slow server from a crashed one? What assumption does this theorem make that isn't true of real networks?

**(c)** Real consensus algorithms (Paxos, Raft, Chandra-Toueg) work around FLP by assuming **partial synchrony**. Define partial synchrony. What is GST? Why does partial synchrony enable consensus when pure asynchrony does not?

**(d)** The team's database has 5 replicas, each with 99.9% individual availability. Assume failures are independent. Calculate the combined availability. Now explain why "independent failures" is usually optimistic in practice — give two concrete reasons why replica failures might be correlated.

**(e)** The CAP theorem says a distributed system can only guarantee 2 of: Consistency, Availability, Partition tolerance. Since network partitions are unavoidable, the real choice is CP vs. AP. Explain what each means for the team's database, give one example of a real system for each, and make a recommendation for their use case (a bank's transaction system).

---

## Question 2 — TCP, the Network Stack, and RPC Performance

**You are building a high-throughput RPC service. Your manager asks you to explain exactly how data gets from a client function call to a server function call and back, and what determines performance.**

**(a)** Draw the OSI model (all 7 layers). For each layer, name one protocol or component relevant to your RPC service. Explain what "encapsulation" means — what does each layer add to the data as it travels down the stack on the sender, and what happens on the receiver?

**(b)** Explain the TCP 3-way handshake. Draw a space-time diagram showing the three messages. What information is established during the handshake that makes reliable ordered delivery possible? What is the cost (in round trips) of the handshake, and when does it matter?

**(c)** TCP provides ordered, reliable delivery. For RPC, why does ordering matter? Give a concrete example where an RPC system would produce wrong results if the underlying transport delivered messages out of order.

**(d)** Compare **serial RPC** vs. **parallel (windowed) RPC** vs. **batched RPC**. Draw a timeline for each showing client and server activity. For each, give the formula for throughput in terms of RTT, window size W, batch size B, and server processing time P. Which strategy would you choose if RTT is large? If RTT is tiny but per-RPC overhead is large?

**(e)** Your service runs on localhost. A colleague suggests adding GZIP compression to reduce the data size. You argue against it. Make your argument. Explain what the loopback interface is, how it transmits data (no actual network hardware), and why the CPU cost of compression outweighs the bandwidth savings. Under what conditions would GZIP actually be beneficial?

---

## Question 3 — Asynchronous Programming: Threads, EPOLL, and Coroutines

**Your server needs to handle 100,000 simultaneous client connections. Explain the three architectural approaches, their trade-offs, and why coroutines are the right choice for pset2's simulation.**

**(a)** Explain the **thread-per-connection** model. What is the memory cost of 100,000 threads? What is the CPU cost of context switching between them? Why does this model break down at scale? Give a specific numerical example: if each thread uses 8MB of stack, how much RAM do 100,000 threads consume?

**(b)** Explain **EPOLL** (or `select`/`poll`). Draw a timeline showing one thread monitoring three connections, handling a readable event on connection 2 while 1 and 3 are idle. What is the key advantage of EPOLL over `select` at large N? What is "callback hell" and why does the EPOLL callback model make code hard to write?

**(c)** Explain how **coroutines** combine the benefits of both models. What does `co_await` do mechanically — where are the local variables saved, and how does the coroutine resume? Why do coroutines use far less memory than threads? Why is cooperative scheduling (coroutines) safe from data races when thread preemption (threads) is not?

**(d)** Draw a timeline showing two coroutines A and B interleaved on a single thread. Coroutine A sends a message and awaits a response. Coroutine B computes something then awaits a timer. Show exactly when each coroutine runs, when it suspends, and what the event loop does when both are suspended.

**(e)** The pset2 simulation uses "simulated time" via `cot::after()`. Explain what simulated time means — how can 15 minutes of virtual time pass in milliseconds of real time? What does the cotamer event loop do when no coroutine is ready? How is this similar to EPOLL's `epoll_wait()` call?

---

## Question 4 — Consensus Algorithms: Paxos, Raft, and Chandra-Toueg

**You must choose a consensus algorithm for a production distributed system. Walk through the key algorithms, their guarantees, and their trade-offs.**

**(a)** Describe Classic Paxos (single-decree). Walk through Phase 1 (Prepare/Promise) and Phase 2 (Accept/Accepted). What does the proposer do with the responses to Prepare? Why must it use the value with the highest ballot number? Draw a space-time diagram for a successful Paxos run with 3 acceptors.

**(b)** What is a **quorum** and why does majority (>N/2) work? Prove the quorum intersection property: any two majority quorums must share at least one member. Why does this property guarantee safety — how does it prevent two different values from being decided?

**(c)** Explain Chandra-Toueg. How does it differ from Paxos? What is the failure detector's role? What class of failure detector (◇P — eventually perfect) does CT require, and what properties must it satisfy? How does a 1500ms timeout approximate an eventually perfect failure detector?

**(d)** Explain Raft. How does Raft differ from Paxos in terms of strong leader, log ordering, and understandability? Why was Raft created if Paxos already existed? Name one production system that uses Raft.

**(e)** A **Replicated State Machine (RSM)** uses consensus as a building block. Explain the RSM architecture: what is the log, how is consensus used for each log entry, and how do replicas stay in sync? Give a concrete example: a key-value store where clients send `SET x=5`. Trace the request from client to all replicas, showing when each replica applies the command.

---

## Question 5 — System Design: Building a Highly Available Service

**You are asked to design a "like counter" service for a social media platform with 100M users. The counter for a post must be consistent across the world, available 99.99%, and handle 1M like events/second.**

**(a)** Why can't you use a single database server for this? Calculate: at 1M writes/second, how long before a 1TB SSD fills up (assuming 50 bytes/write)? What is the SPOF risk? What is the maximum availability of a single server that reboots for patches once a month (30min downtime)?

**(b)** You decide to replicate across 5 servers. Draw a space-time diagram showing a write ("like") that must be committed on a majority before responding to the client. How many servers must acknowledge before you respond? What happens if 2 servers are unreachable — can you still commit?

**(c)** During a network partition, half your servers are in region A and half in region B (plus one could be in either). Using the CAP theorem, explain what choice you must make. If you choose **CP**: what does the minority partition do when a write arrives? If you choose **AP**: what happens and how do you reconcile later?

**(d)** A clever engineer suggests using **eventual consistency** to avoid the latency cost of consensus. Instead of waiting for a majority, each server immediately acknowledges writes and syncs in the background. What are the trade-offs? Give a concrete scenario where a user sees a like count go backward (from 100 to 97 then back to 101) due to eventual consistency. Is this acceptable for a like counter?

**(e)** The service needs to handle 1M like events/second with sub-10ms response latency. Describe how **batching** and **async windowing** would help at the network layer. What is Little's Law and how would you use it to calculate the required in-flight window size given 5ms average RTT and 1M requests/second throughput target?

---

## Question 6 — Space-Time Diagrams and Distributed Reasoning

**This question tests your ability to read, draw, and reason about space-time diagrams.**

**(a)** Draw a space-time diagram for the TCP 3-way handshake between a client and server that are 50ms RTT apart. Label each message (SYN, SYN-ACK, ACK) and mark when the connection is established on each side. If the client immediately sends an RPC request after the ACK, at what time (relative to t=0) does the server receive it?

**(b)** Draw a space-time diagram for **long polling** vs **short polling** (poll every 200ms). An event occurs on the server at t=150ms. Show: when the client sends each request, when the server responds, and when the client learns about the event. Label the "notification latency" for each approach.

**(c)** The **happened-before** relation (→) is defined as: (i) if A and B are events on the same process and A precedes B, then A → B; (ii) if A is a send and B is the corresponding receive, then A → B; (iii) transitivity. Given this diagram:

```
Server P:  •a ─send─►
Server Q:         •b(recv) ─send─►
Server R:                    •c(recv)  •d(local)
```

List all happened-before relationships. Which pairs of events are concurrent? Why does concurrency matter for a replicated system?

**(d)** Draw a space-time diagram showing a **network partition** between two groups (servers {A,B} and server {C}) in a 3-server CT consensus system. Show:
- The partition starting at t=0
- {A,B} completing consensus on "red"
- {C} failing to form a quorum
- The partition healing at t=5000ms
- {C} catching up

Label each phase and explain why {C} cannot proceed alone.

**(e)** A bug causes Server 1 to send its DECIDE message with the wrong color (it sends "blue" when it should send "red"). Draw the space-time diagram showing Nancy detecting this. At exactly what point in the diagram does Nancy print `*** CONSENSUS ERROR! ***`? What check in Nancy's code catches this, and what does it compare?

---

## Question 7 — Miscellaneous Concepts

**These are the kinds of "misc" questions that test breadth of understanding.**

**(a)** Explain the difference between **at-most-once**, **at-least-once**, and **exactly-once** delivery semantics. For each, describe an RPC system that implements it and give a concrete example of when each is appropriate. What does "idempotent" mean, and which delivery semantic requires idempotency?

**(b)** A junior engineer asks: "What is the Two Generals Problem and why can't we just solve it by sending enough messages?" Explain the problem, the proof that it's unsolvable over a lossy channel, and what real systems do instead (accept probability of failure, assume partial synchrony, use consensus). How does TCP's TIME_WAIT state relate to this problem?

**(c)** Explain **Byzantine fault tolerance** vs. **crash-stop fault tolerance**. What is the minimum number of servers needed to tolerate f Byzantine faults? f crash-stop faults? Why does Byzantine tolerance require more servers? Give a real-world example where Byzantine faults are a concern (hint: blockchains) and one where crash-stop is sufficient (hint: data center databases).

**(d)** You are building a notification service. Users must be notified within 1 second of an event. You consider: short polling (every 500ms), long polling, WebSockets, and server-sent events. For each, explain the latency characteristics, the server resource cost (connections, threads), and the client implementation complexity. Which would you choose and why?

**(e)** Explain **observability** in distributed systems. What are the three pillars (logs, metrics, traces)? For a distributed RPC service like pset1, what would you log, what metrics would you expose, and what would a trace of a single request look like? How does pset2's `--verbose` flag relate to observability?

**(f)** A distributed key-value store claims to be "linearizable." Explain what linearizability means using a concrete timeline: Client A writes `x=5` (takes 10ms), then Client B reads `x` (starts 1ms after A's write completes). What does linearizability guarantee B sees? Now show a scenario (draw a timeline) where a non-linearizable system returns an incorrect result. What weaker consistency model would allow this behavior?

---

## Question 8 — Failure Detection and Time in Distributed Systems

**Failure detection is the core challenge that makes consensus hard. Walk through the problem from first principles.**

**(a)** Explain why it is **fundamentally impossible** to build a perfect failure detector in a purely asynchronous system. The argument goes: suppose you have a perfect failure detector and server A sends a message to server B but B does not respond. You suspect B. But B might just be slow. Formalize this argument — what property of asynchronous systems prevents you from ever being certain? What two behaviors are indistinguishable?

**(b)** Define the two key properties of an **eventually perfect failure detector (◇P)**:
- **Strong completeness**: eventually, every crashed process is permanently suspected.
- **Eventual strong accuracy**: eventually, no correct process is suspected.

Explain why "eventually" is necessary for each. Give an example of a system that satisfies strong completeness but not eventual strong accuracy, and vice versa. Why does CT need ◇P (not just any failure detector)?

**(c)** A **timeout-based failure detector** is implemented as: "if I haven't heard from server X in T milliseconds, suspect X." Explain how to tune T. What happens if T is too small? Too large? In the pset2 implementation, T=1500ms and the normal link delay is 20ms. Draw a timeline showing a false suspicion (T fires before a slow but eventually delivered message arrives). Draw another showing a true detection (server really crashed).

**(d)** A real datacenter network has a measured 99th-percentile message latency of 10ms. You want your failure detector to have a false-positive rate of less than 1% (i.e., fewer than 1 in 100 suspicions are wrong). What timeout T should you set? How does this calculation change if your goal is a false-positive rate of 0.1%? What is the fundamental trade-off between detection speed and accuracy?

**(e)** Chandra and Toueg proved that consensus is solvable if and only if you have access to a failure detector of class ◇P or stronger (in the crash-stop model, with a majority of correct processes). Explain what this means for a practical system designer. If your network is too unreliable for a timeout-based ◇P detector to work (too many false suspicions), what are your options? Name two real-world approaches.

---

## Question 9 — Networking Deep Dive: From Bits to RPC

**Walk through the complete journey of one RPC request — from the function call in application code to the response being processed — describing what happens at each layer of the network stack.**

**(a)** The client calls `request.send()` in Cap'n Proto. Trace what happens at each OSI layer on the **sending** side: Application (Cap'n Proto framing), Transport (TCP segmentation, sequence numbers), Network (IP routing and addressing), Data Link (Ethernet frame, MAC address). What does each layer add to the data as it moves down?

**(b)** The packet arrives at the server's NIC. Trace what happens on the **receiving** side, bottom to top: NIC interrupt, kernel network stack reassembling TCP segments, socket buffer, application calling `read()` or equivalent. At which layer does ordering happen? At which layer does reliability happen? When does the Cap'n Proto code finally see the data?

**(c)** TCP uses **flow control** (receiver window) and **congestion control** (AIMD). Explain each:
- Flow control: what problem does it solve? How does the receiver communicate its available buffer space to the sender?
- Congestion control: what problem does it solve? Explain Additive Increase Multiplicative Decrease (AIMD) — what triggers a multiplicative decrease? What does the sawtooth throughput graph look like?
How do both of these relate to the pset1 windowing approach?

**(d)** A packet is sent from Boston to San Francisco (RTT ≈ 70ms) over a 100Mbps link. The maximum TCP segment size is 1460 bytes. Using the bandwidth-delay product formula (`BDP = bandwidth × RTT`), calculate how many bytes can be "in flight" at maximum throughput. How many TCP segments is that? If the TCP window is capped at 65,535 bytes (the old 16-bit limit), what is the maximum achievable throughput? What TCP extension fixes this?

**(e)** Explain **DNS** and its role in distributed systems. When a client calls `client_connect("server.example.com:8080")`, what happens before a TCP connection is established? What is a DNS cache and why does it matter for system availability? Describe one failure scenario where a DNS misconfiguration causes a distributed system to fail, and one where DNS is used as a load balancing mechanism (hint: round-robin DNS).

---

## Question 10 — Proving Correctness: From Testing to Formal Verification

**Distributed systems are notoriously hard to test. Walk through the spectrum of testing approaches and their trade-offs.**

**(a)** Explain the difference between **testing** and **formal verification**. What does it mean to "prove" a distributed algorithm correct? In pset2, running `-R 1000000` tests one million random seeds. What does passing all million seeds prove? What does it NOT prove? Give a concrete property of CT that testing cannot verify.

**(b)** **Model checking** exhaustively explores all reachable states of a system. TLA+ with TLC can model check a small CT implementation. Explain what a "state" is in this context (server variables, message queues, round numbers) and how state explosion occurs. If each server has 3 variables each with 10 possible values and there are 3 servers, how many possible states are there? Why does model checking become infeasible for large systems?

**(c)** **Property-based testing** (like pset2's `-R COUNT`) generates random inputs and checks invariants automatically. Explain: what are the invariants being checked in pset2? (State them formally: for every run, for every pair of DECIDE messages received by Nancy...). What makes a good random test generator for a distributed system — what parameters should you randomize beyond just the timing?

**(d)** A technique called **chaos engineering** (popularized by Netflix's "Chaos Monkey") deliberately injects failures into production systems to verify that fault-tolerance mechanisms work. Explain how pset2's seven broken variants relate to chaos engineering. What would a chaos engineering test look like for pset1 — what failures would you inject, and what invariants would you check?

**(e)** The pset2 TURNIN.md mentions using TLA+ to model the `disable_failure` broken variant. Explain what a TLA+ model consists of (state variables, initial predicate, next-state relation, invariants). Write out in English (not TLA+ syntax) what the key invariant would be for CT safety: what must be true of all reachable states? What would a counterexample trace look like — what would the TLC model checker report when it finds a violation?
