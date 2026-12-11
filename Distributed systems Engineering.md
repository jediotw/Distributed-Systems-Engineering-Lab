# 1. Distributed Systems Patterns and Architecture
Learn problem it solves, then implementing it, introducing failures, and observing how the system behaves.

---

# Phase 1 — Service Architecture

| Milestone | Topic                      | What we'll implement                                                        |
| --------- | -------------------------- | --------------------------------------------------------------------------- |
| 1         | Microservices Architecture | Identify service boundaries, responsibilities, and dependencies.            |
| 2         | Database per Service       | Independent PostgreSQL databases for Wallet, Transaction, and Notification. |
| 3         | API Gateway                | Build a central entry point for client requests.                            |
| 4         | Backend for Frontend (BFF) | Create separate API interfaces for different clients.                       |
| 5         | Service Discovery          | Implement service registration and discovery.                               |

**Practical outcome:** Multiple independently deployable services communicating through defined interfaces.

# Phase 2 — Inter-Service Communication

| Milestone | Topic | What we'll implement |
|---|---|---|
| 6 | Synchronous Communication | REST and gRPC between services. |
| 7 | Asynchronous Communication | Introduce RabbitMQ or Kafka. |
| 8 | Event-Driven Architecture | Publish and consume domain events. |
| 9 | Publish/Subscribe | Multiple consumers responding to the same event. |
| 10 | Message Ordering | Understand ordering guarantees and partition-based ordering. |

**Practical experiment:**

A user transfers money:

1. Wallet service initiates the transfer.
2. Transaction service processes it.
3. Notification service receives an event.
4. Notification service sends a notification asynchronously.

We'll investigate what happens when a consumer is unavailable.

# Phase 3 — Distributed Transactions

This is one of the most important phases.

| Milestone | Topic | What we'll implement |
|---|---|---|
| 11 | Saga Pattern | Distributed transaction across Wallet and Transaction services. |
| 12 | Saga Orchestration | Central coordinator manages transaction steps. |
| 13 | Saga Choreography | Services coordinate through events. |
| 14 | Transactional Outbox | Atomically persist business data and outgoing events. |
| 15 | Inbox Pattern | Deduplicate incoming messages. |
| 16 | Idempotency | Prevent duplicate financial operations. |
| 17 | Two-Phase Commit | Understand distributed atomic commit and its trade-offs. |

**Practical experiment:**

A wallet transfer involves:

```text
Wallet A
   |
   v
Debit Account A
   |
   v
Credit Account B
   |
   v
Transaction Completed
```

What if Account A is debited but Account B cannot be credited?

We'll implement compensating transactions and test failure scenarios.

# Phase 4 — Resilience and Fault Tolerance

| Milestone | Topic | What we'll implement |
|---|---|---|
| 18 | Timeout | Prevent indefinitely waiting requests. |
| 19 | Retry | Retry transient failures. |
| 20 | Exponential Backoff | Prevent aggressive retry loops. |
| 21 | Circuit Breaker | Stop sending requests to unhealthy services. |
| 22 | Bulkhead | Isolate failures between service components. |
| 23 | Fallback | Provide alternative behavior when dependencies fail. |
| 24 | Rate Limiting | Protect services against excessive requests. |
| 25 | Backpressure | Control incoming work when consumers cannot keep up. |

**Practical experiment:**

Make the Transaction service unavailable.

Observe:
- How does the Wallet service respond?
- Does it continue accepting requests?
- Does it retry?
- Does the circuit breaker open?
- What happens to queued messages?

# Phase 5 — Data Architecture Patterns

| Milestone | Topic | What we'll implement |
|---|---|---|
| 26 | CQRS | Separate command and query responsibilities. |
| 27 | Event Sourcing | Store state changes as an ordered event history. |
| 28 | Materialized Views | Build read-optimized representations. |
| 29 | Change Data Capture (CDC) | Capture database changes and publish them. |
| 30 | Eventual Consistency | Handle temporary inconsistencies between services. |
| 31 | Read-your-writes | Ensure users can observe their own updates. |
| 32 | Database Sharding | Partition data across database instances. |

**Practical experiment:**

Build a wallet transaction history using a read model.

Compare:
- Direct database queries.
- CQRS read models.
- Event-driven materialized views.

# Phase 6 — Deployment and Infrastructure Patterns

| Milestone | Topic | What we'll implement |
|---|---|---|
| 33 | Reverse Proxy | Nginx in front of application services. |
| 34 | Load Balancing | Distribute traffic across service instances. |
| 35 | Sidecar Pattern | Run a supporting container alongside an application. |
| 36 | Ambassador Pattern | Proxy external communication through a companion container. |
| 37 | Adapter Pattern | Normalize communication with external systems. |
| 38 | Service Mesh | Introduce Istio or Linkerd concepts and capabilities. |
| 39 | Ingress | Route external traffic into Kubernetes. |
| 40 | ConfigMaps and Secrets | Externalize application configuration and credentials. |

**Practical experiment:**

Deploy the services into K3s and investigate:

- How does traffic enter the cluster?
- How does it reach the correct service?
- How are service instances discovered?
- How does a sidecar intercept communication?

# Phase 7 — Deployment Strategies

| Milestone | Topic | What we'll implement |
|---|---|---|
| 41 | Rolling Deployment | Gradually replace application instances. |
| 42 | Blue-Green Deployment | Maintain two deployment environments. |
| 43 | Canary Deployment | Gradually expose a new version to users. |
| 44 | Feature Flags | Control functionality independently of deployments. |
| 45 | Traffic Splitting | Route traffic based on users, regions, or rules. |
| 46 | Zero-Downtime Deployment | Handle deployments without interrupting service. |

**Practical experiment:**

```text
Incoming Traffic
       |
       v
   Gateway
       |
       +------ 90% ------> Transaction v1
       |
       +------ 10% ------> Transaction v2
```

We'll progressively increase traffic to v2 and observe its behavior.

# Phase 8 — Observability and Operations

| Milestone | Topic | What we'll implement |
|---|---|---|
| 47 | Structured Logging | Consistent machine-readable logs. |
| 48 | Correlation IDs | Track requests across services. |
| 49 | Distributed Tracing | Trace requests across service boundaries. |
| 50 | Metrics | Measure latency, throughput, errors, and resource usage. |
| 51 | Health Checks | Liveness, readiness, and startup probes. |
| 52 | Alerting | Detect operational problems. |
| 53 | SLO and SLA | Define reliability objectives. |
| 54 | Incident Analysis | Investigate failures using logs, traces, and metrics. |

**Practical experiment:**

Generate traffic using k6, introduce service failures, and investigate the resulting traces and metrics using Prometheus, Grafana, and Loki.

# Phase 9 — Security Architecture

| Milestone | Topic | What we'll implement |
|---|---|---|
| 55 | Service-to-Service Authentication | Authenticate internal service requests. |
| 56 | mTLS | Encrypt and authenticate service communication. |
| 57 | Zero Trust | Establish explicit identity and authorization boundaries. |
| 58 | Secrets Management | Integrate an external secret-management solution. |
| 59 | Authorization | Implement service-level access control. |
| 60 | API Security | Protect public APIs against abuse and unauthorized access. |

---
## How we'll implement each milestone

I recommend following the same learning cycle for every milestone:

1. **Problem:** What real-world engineering problem exists?
2. **Fundamentals:** Why does the problem exist?
3. **Architecture:** How does the pattern solve it?
4. **Implementation:** Implement it in the Wallet Microservices project.
5. **Failure injection:** Break components and observe behavior.
6. **Production perspective:** Understand trade-offs and limitations.

# # Distributed Systems Implementations

The goal is to build a practical understanding of distributed systems by implementing their algorithms, patterns, and architectures.
# Phase 1 — Distributed Systems Fundamentals

**Goal:** Understand why distributed systems are fundamentally difficult.

| Milestone | Concept                 | Implementation                                     |
| --------- | ----------------------- | -------------------------------------------------- |
| 1         | Distributed processes   | Run three independent Go processes.                |
| 2         | Network communication   | Implement TCP-based node communication.            |
| 3         | Network failures        | Simulate delayed, dropped, and reordered messages. |
| 4         | Physical clock problems | Simulate clock skew and clock drift.               |
| 5         | Lamport clocks          | Implement logical clocks.                          |
| 6         | Vector clocks           | Detect causal relationships and concurrent events. |
| 7         | Hybrid Logical Clocks   | Combine physical and logical time.                 |

**Outcome:** Understand time, causality, concurrency, and unreliable communication.

# Phase 2 — Coordination and Membership

**Goal:** Understand how independent nodes coordinate.

|Milestone|Concept|Implementation|
|---|---|---|
|8|Heartbeats|Nodes periodically announce their health.|
|9|Failure Detection|Detect unavailable nodes using timeouts.|
|10|Phi Accrual Detector|Implement suspicion-based failure detection.|
|11|Bully Algorithm|Implement leader election.|
|12|Ring Election|Implement another leader election algorithm.|
|13|Distributed Membership|Maintain a list of active nodes.|
|14|Gossip Protocol|Exchange membership information between nodes.|
|15|Epidemic Broadcast|Propagate information across the cluster.|

**Outcome:** Build a small cluster where nodes discover failures and coordinate membership.

# Phase 3 — Consensus and Replication

**Goal:** Understand how multiple machines agree on distributed state.

|Milestone|Concept|Implementation|
|---|---|---|
|16|Primary-Backup Replication|Replicate data between nodes.|
|17|Quorum|Implement read and write quorum.|
|18|Consensus Fundamentals|Understand safety, liveness, and majority agreement.|
|19|Raft|Implement leader election and log replication.|
|20|Raft Persistence|Persist logs and snapshots.|
|21|Paxos|Implement basic Paxos.|
|22|Multi-Paxos|Understand repeated consensus decisions.|
|23|Split-Brain|Simulate network partitions and competing leaders.|
|24|Chain Replication|Implement a chain of replicas.|

**Outcome:** Build a replicated key-value store and understand the foundations of systems such as etcd.

# Phase 4 — Distributed Data Management

**Goal:** Understand how distributed databases store, synchronize, and retrieve data.

|Milestone|Concept|Implementation|
|---|---|---|
|25|Consistent Hashing|Distribute keys across nodes.|
|26|Virtual Nodes|Improve distribution across physical nodes.|
|27|Rendezvous Hashing|Implement an alternative partitioning strategy.|
|28|Read Repair|Repair stale replicas during reads.|
|29|Anti-Entropy|Synchronize replicas periodically.|
|30|Merkle Trees|Detect differences between replicas efficiently.|
|31|Hinted Handoff|Temporarily store writes for unavailable nodes.|
|32|CRDTs|Implement G-Counter and PN-Counter.|
|33|Advanced CRDTs|Implement OR-Set.|
|34|Consistency Models|Simulate linearizable, causal, and eventual consistency.|

**Outcome:** Build a small distributed database with partitioning, replication, and conflict resolution.

# Phase 5 — Distributed Coordination

**Goal:** Safely coordinate operations across independent services and machines.

|Milestone|Concept|Implementation|
|---|---|---|
|35|Mutual Exclusion|Implement Lamport mutual exclusion.|
|36|Ricart–Agrawala|Implement distributed mutual exclusion.|
|37|Distributed Locks|Coordinate access to shared resources.|
|38|Leases|Implement time-bounded locks.|
|39|Fencing Tokens|Prevent stale lock holders from modifying resources.|
|40|Deadlock Detection|Detect distributed deadlocks.|

**Outcome:** Understand how distributed applications coordinate access to shared resources.

---

# Phase 6 — Microservices Architecture

**Goal:** Apply distributed systems concepts to real applications.

We'll use the existing Wallet Microservices project.

|Milestone|Concept|Implementation|
|---|---|---|
|41|Service Boundaries|Define Wallet, Transaction, and Notification responsibilities.|
|42|Database per Service|Give each service independent database ownership.|
|43|API Gateway|Build a central entry point.|
|44|BFF|Create client-specific API interfaces.|
|45|Service Discovery|Discover services dynamically.|
|46|REST Communication|Implement synchronous service communication.|
|47|gRPC|Implement efficient service-to-service RPC.|
|48|Message Broker|Introduce Kafka or RabbitMQ.|
|49|Pub/Sub|Implement publish-subscribe communication.|
|50|Event-Driven Architecture|Connect services through domain events.|
|51|Message Ordering|Understand ordering guarantees and partitions.|

**Outcome:** Build independently deployable services that communicate synchronously and asynchronously.

# Phase 7 — Distributed Transactions

**Goal:** Maintain business correctness across multiple services.

|Milestone|Concept|Implementation|
|---|---|---|
|52|Two-Phase Commit|Implement a distributed transaction coordinator.|
|53|Three-Phase Commit|Understand its additional coordination phase and limitations.|
|54|Saga Orchestration|Coordinate distributed transactions centrally.|
|55|Saga Choreography|Coordinate through events.|
|56|Compensating Transactions|Reverse completed business operations.|
|57|Transactional Outbox|Atomically persist business changes and outgoing events.|
|58|Inbox Pattern|Deduplicate incoming messages.|
|59|Idempotency|Prevent duplicate business operations.|
|60|Delivery Semantics|Understand at-most-once, at-least-once, and effectively-once processing.|

**Outcome:** Build reliable wallet transfers across multiple services, including failure recovery.

# Phase 8 — Resilience Engineering

**Goal:** Prevent individual service failures from becoming system-wide failures.

|Milestone|Concept|Implementation|
|---|---|---|
|61|Timeout|Bound waiting time for dependencies.|
|62|Retry|Retry transient failures.|
|63|Exponential Backoff|Prevent retry storms.|
|64|Circuit Breaker|Isolate unhealthy dependencies.|
|65|Bulkhead|Isolate resource consumption.|
|66|Fallback|Provide alternative behavior.|
|67|Rate Limiting|Control incoming traffic.|
|68|Backpressure|Control overloaded consumers.|
|69|Load Balancing|Distribute requests across instances.|
|70|Power of Two Choices|Implement a load-balancing strategy.|

**Outcome:** Make the system tolerate partial failures and traffic spikes.

# Phase 9 — Data Architecture

**Goal:** Design systems for high-volume reads, writes, and evolving data.

|Milestone|Concept|Implementation|
|---|---|---|
|71|CQRS|Separate command and query models.|
|72|Event Sourcing|Store state changes as events.|
|73|Materialized Views|Build optimized read models.|
|74|Change Data Capture|Capture database changes.|
|75|Eventual Consistency|Handle temporarily inconsistent data.|
|76|Read-your-writes|Preserve read-after-write expectations.|
|77|Database Sharding|Partition database data.|
|78|Schema Evolution|Evolve database and event schemas safely.|

**Outcome:** Build scalable read and write architectures.

# Phase 10 — Infrastructure and Deployment Patterns

**Goal:** Understand how distributed applications are deployed and connected.

|Milestone|Concept|Implementation|
|---|---|---|
|79|Reverse Proxy|Configure Nginx.|
|80|Load Balancer|Distribute traffic across application instances.|
|81|Sidecar|Deploy a companion container.|
|82|Ambassador|Proxy external communication.|
|83|Adapter|Normalize external integrations.|
|84|Kubernetes Service|Expose applications inside the cluster.|
|85|Ingress|Route external traffic into Kubernetes.|
|86|ConfigMaps|Externalize configuration.|
|87|Secrets|Manage application credentials.|
|88|Service Mesh|Explore Istio or Linkerd.|

**Outcome:** Deploy and connect distributed services in Kubernetes.

# Phase 11 — Deployment Strategies

**Goal:** Release new versions without disrupting users.

|Milestone|Concept|Implementation|
|---|---|---|
|89|Rolling Deployment|Gradually replace application instances.|
|90|Blue-Green|Maintain two deployment environments.|
|91|Canary|Gradually expose a new version.|
|92|Feature Flags|Control features independently of deployment.|
|93|Traffic Splitting|Route requests based on rules.|
|94|Zero-Downtime Deployment|Coordinate application and database changes safely.|

**Outcome:** Safely release new application versions.

# Phase 12 — Observability and Operations

**Goal:** Understand what is happening inside a distributed application.

|Milestone|Concept|Implementation|
|---|---|---|
|95|Structured Logging|Implement structured logs.|
|96|Correlation IDs|Track requests across services.|
|97|Distributed Tracing|Trace cross-service requests.|
|98|Metrics|Measure latency, throughput, and errors.|
|99|Prometheus|Collect metrics.|
|100|Grafana|Build monitoring dashboards.|
|101|Loki|Centralize application logs.|
|102|Alerting|Detect operational problems.|
|103|SLO / SLA|Define reliability objectives.|
|104|Incident Analysis|Investigate production-style failures.|

**Outcome:** Operate and troubleshoot a distributed system.

# Phase 13 — Security Architecture

**Goal:** Secure communication and access across services.

|Milestone|Concept|Implementation|
|---|---|---|
|105|Service Authentication|Authenticate internal service requests.|
|106|mTLS|Authenticate and encrypt service communication.|
|107|Zero Trust|Establish explicit identity and authorization boundaries.|
|108|Secrets Management|Integrate external secret management.|
|109|Service Authorization|Implement service-level permissions.|
|110|API Security|Protect public APIs.|

**Outcome:** Establish security boundaries across the distributed system.

---

## Final roadmap summary

|Phase|Subject|Milestones|
|---|---|--:|
|1|Fundamentals|1–7|
|2|Coordination and Membership|8–15|
|3|Consensus and Replication|16–24|
|4|Distributed Data Management|25–34|
|5|Distributed Coordination|35–40|
|6|Microservices Architecture|41–51|
|7|Distributed Transactions|52–60|
|8|Resilience Engineering|61–70|
|9|Data Architecture|71–78|
|10|Infrastructure and Deployment|79–88|
|11|Deployment Strategies|89–94|
|12|Observability and Operations|95–104|
|13|Security Architecture|105–110|
|**Total**||**110 milestones**|

---

## How we'll approach implementation

Three rules will guide the entire program:

**1. Implement algorithms independently.**

For example, implement Raft in Go before studying how etcd uses it. Don't hide the algorithm behind an existing library.

**2. Integrate patterns into the a microservice project.**

For example, implement Saga, Outbox, Inbox, and idempotency using actual wallet transfers.

**3. Introduce failures deliberately.**

For every important milestone, test scenarios such as:

- A node crashes.
- A network request gets delayed.
- A message gets delivered twice.
- A database becomes unavailable.
- A service restarts midway through a transaction.
- A new deployment introduces a bug.


# Complete Distributed Systems Engineering

This covers **theory, algorithms, architecture, implementation, operations, and reliability engineering**.

## 1. Complete Domain Map

|#|Domain|Coverage|Practical implementation|
|--:|---|---|---|
|1|Distributed Systems Fundamentals|Complete|Distributed system simulator|
|2|Distributed Clocks and Ordering|Complete|Logical clock simulator|
|3|Coordination and Leader Election|Complete|Distributed coordination cluster|
|4|Consensus Algorithms|Complete|Raft-based replicated KV store|
|5|Replication and Consistency|Complete|Replicated database|
|6|Distributed Data Structures|Complete|CRDT-based collaborative system|
|7|Distributed Storage Engines|Complete|Miniature storage engine|
|8|Distributed Transactions|Complete|Distributed transaction coordinator|
|9|Messaging and Stream Processing|Complete|Distributed message broker|
|10|Microservices Architecture|Complete|Production-style Wallet platform|
|11|Resilience Engineering|Complete|Fault-tolerant microservices|
|12|Distributed Scheduling|Complete|Distributed job scheduler|
|13|Multi-Region Architecture|Complete|Multi-region distributed application|
|14|Observability and Security|Complete|Observable, secured service platform|
|15|Chaos Engineering and Reliability|Complete|Chaos and reliability testing platform|

---

# 2. Detailed Curriculum

## Domain 1 — Distributed Systems Fundamentals

**Objective:** Understand why distributed systems are fundamentally different from single-machine applications.

|Topics|
|---|
|Distributed vs centralized systems|
|Distributed system properties|
|Partial failure|
|Network latency and bandwidth|
|Network partitions|
|Message loss, duplication, and reordering|
|Synchronous vs asynchronous systems|
|Partial synchrony|
|Physical clock skew and drift|
|CAP theorem|
|PACELC theorem|
|FLP impossibility|
|Safety and liveness|
|Failure models: crash, omission, timing, Byzantine|
|End-to-end argument|
|Fallacies of distributed computing|

**Implementation:** Build a distributed simulator with configurable network delays, dropped messages, duplicated messages, and node crashes.

## Domain 2 — Distributed Clocks and Ordering

**Objective:** Understand how independent machines establish event ordering.

|Topics|
|---|
|Physical clocks|
|Clock synchronization|
|NTP|
|Clock skew and drift|
|Lamport clocks|
|Happened-before relationship|
|Causal ordering|
|Vector clocks|
|Concurrent events|
|Hybrid Logical Clocks (HLC)|
|Total ordering|
|Logical timestamps|
|Causal broadcast|

**Implementation:** Three-node event-ordering simulator.

## Domain 3 — Coordination and Leader Election

**Objective:** Understand how independent nodes coordinate cluster operations.

|Topics|
|---|
|Heartbeats|
|Failure detection|
|Timeout-based detection|
|Phi Accrual Failure Detector|
|Bully Algorithm|
|Ring Election Algorithm|
|Distributed membership|
|Gossip-based membership|
|Epidemic broadcast|
|Distributed mutual exclusion|
|Lamport mutual exclusion|
|Ricart–Agrawala|
|Distributed locks|
|Leases|
|Fencing tokens|
|Split-brain prevention|

**Implementation:** Five-node coordination cluster.

## Domain 4 — Consensus Algorithms

**Objective:** Understand how distributed nodes agree on decisions.

|Topics|
|---|
|Consensus problem|
|Safety and liveness|
|Majority voting|
|Quorum intersection|
|Paxos|
|Multi-Paxos|
|Raft|
|Leader election in Raft|
|Log replication|
|Log matching property|
|Commit index|
|Term and epoch|
|Persistent state|
|Snapshots|
|Log compaction|
|Joint consensus|
|Membership changes|
|Byzantine Fault Tolerance|
|PBFT fundamentals|
|Zab|
|Viewstamped Replication|

**Implementation:** Raft-based replicated key-value store.

## Domain 5 — Replication and Consistency

**Objective:** Understand how distributed systems maintain multiple copies of data.

|Topics|
|---|
|Primary-backup replication|
|Synchronous replication|
|Asynchronous replication|
|Chain replication|
|Leader-follower replication|
|Multi-leader replication|
|Active-active replication|
|Quorum reads and writes|
|Read repair|
|Anti-entropy|
|Hinted handoff|
|Replication lag|
|Strong consistency|
|Eventual consistency|
|Causal consistency|
|Sequential consistency|
|Linearizability|
|Serializability|
|Read-your-writes consistency|
|Monotonic reads|
|Monotonic writes|
|Session consistency|
|Consistency vs availability trade-offs|

**Implementation:** Three-node replicated database with configurable consistency guarantees.

## Domain 6 — Distributed Data Structures

**Objective:** Understand data structures that work across independent nodes.

|Topics|
|---|
|Consistent hashing|
|Virtual nodes|
|Rendezvous hashing|
|Distributed Hash Tables|
|Chord|
|Kademlia|
|Gossip-based data dissemination|
|Bloom filters|
|Counting Bloom filters|
|HyperLogLog|
|Count-Min Sketch|
|G-Counter|
|PN-Counter|
|G-Set|
|OR-Set|
|LWW-Register|
|CRDTs|
|Conflict resolution|
|State-based CRDTs|
|Operation-based CRDTs|

**Implementation:** Distributed cache and collaborative counter.

## Domain 7 — Distributed Storage Engines

**Objective:** Understand how databases physically store, retrieve, and recover data.

|Topics|
|---|
|Storage engine fundamentals|
|Page-based storage|
|B-Trees|
|B+ Trees|
|LSM Trees|
|Memtables|
|SSTables|
|Write-Ahead Logging (WAL)|
|Checkpoints|
|Snapshots|
|Log compaction|
|Bloom filters in storage engines|
|MVCC|
|Transaction isolation|
|Buffer pools|
|Indexing|
|Crash recovery|
|Data durability|
|Replication logs|
|Storage consistency|

**Implementation:** Build a miniature key-value storage engine with WAL, indexing, snapshots, and crash recovery.

## Domain 8 — Distributed Transactions

**Objective:** Maintain business correctness across multiple databases and services.

|Topics|
|---|
|ACID|
|Transaction isolation|
|Read committed|
|Repeatable read|
|Serializable isolation|
|Optimistic concurrency control|
|Pessimistic concurrency control|
|Two-Phase Commit (2PC)|
|Three-Phase Commit (3PC)|
|Saga orchestration|
|Saga choreography|
|Compensating transactions|
|Transactional Outbox|
|Inbox pattern|
|Idempotency|
|Deduplication|
|At-most-once delivery|
|At-least-once delivery|
|Effectively-once processing|
|Distributed deadlocks|
|Transaction recovery|

**Implementation:** Distributed wallet transfer system with failure recovery.

## Domain 9 — Messaging and Stream Processing

**Objective:** Understand how systems exchange and process continuous streams of events.

|Topics|
|---|
|Message queues|
|Publish/Subscribe|
|Event-driven architecture|
|Message brokers|
|Kafka architecture|
|RabbitMQ architecture|
|Topics and partitions|
|Partition assignment|
|Consumer groups|
|Consumer rebalancing|
|Offset management|
|Message ordering|
|Delivery guarantees|
|Dead Letter Queues|
|Retry queues|
|Event replay|
|Event retention|
|Stream processing|
|Event time|
|Processing time|
|Windowing|
|Watermarks|
|Late-arriving events|
|Stream joins|
|Event sourcing|

**Implementation:** Miniature distributed message broker and event processor.

## Domain 10 — Microservices Architecture

**Objective:** Understand how large applications are decomposed into independently deployable services.

|Topics|
|---|
|Monolith vs microservices|
|Domain-Driven Design|
|Bounded Contexts|
|Service boundaries|
|Database per Service|
|API Gateway|
|Backend for Frontend|
|Service discovery|
|REST|
|gRPC|
|Synchronous communication|
|Asynchronous communication|
|Event-driven architecture|
|Saga|
|Outbox|
|CQRS|
|Event sourcing|
|Sidecar|
|Ambassador|
|Adapter|
|Service mesh|
|Strangler Fig|
|Anti-Corruption Layer|
|Shared-nothing architecture|
|Modular monolith|

**Implementation:** Evolve your existing Wallet Microservices platform.

## Domain 11 — Resilience Engineering

**Objective:** Make systems continue functioning when individual components fail.

|Topics|
|---|
|Timeouts|
|Retries|
|Exponential backoff|
|Jitter|
|Circuit breakers|
|Bulkheads|
|Fallbacks|
|Rate limiting|
|Token bucket|
|Leaky bucket|
|Backpressure|
|Load shedding|
|Graceful degradation|
|Connection pooling|
|Resource isolation|
|Retry storms|
|Cascading failures|
|Queue saturation|
|Adaptive concurrency|
|Load balancing|
|Power of Two Choices|

**Implementation:** Fault-tolerant microservices with controlled failure injection.

## Domain 12 — Distributed Scheduling

**Objective:** Understand how work is assigned and executed across multiple machines.

|Topics|
|---|
|Distributed task scheduling|
|Job queues|
|Worker pools|
|Work stealing|
|Task leasing|
|Leader-based scheduling|
|Priority scheduling|
|Fair scheduling|
|Task dependencies|
|DAG scheduling|
|Task retries|
|Delayed jobs|
|Periodic jobs|
|Duplicate task execution|
|Task checkpoints|
|Resource allocation|
|CPU and memory scheduling|
|GPU scheduling|
|Scheduler failover|
|Job recovery|

**Implementation:** Distributed job scheduler with multiple Go workers.

## Domain 13 — Multi-Region Architecture

**Objective:** Understand how applications operate across geographically distributed infrastructure.

|Topics|
|---|
|Single-region architecture|
|Active-passive architecture|
|Active-active architecture|
|Geo-replication|
|Cross-region replication|
|Global load balancing|
|Geo-routing|
|Regional failover|
|Disaster recovery|
|Recovery Point Objective (RPO)|
|Recovery Time Objective (RTO)|
|Data locality|
|WAN latency|
|Cross-region consistency|
|Conflict resolution|
|Region isolation|
|Split-brain across regions|
|Multi-region quorum|
|Data residency|
|Regional capacity planning|

**Implementation:** Two-region application simulator with latency, replication, and regional failure injection.

## Domain 14 — Observability and Security

**Objective:** Understand how to monitor, troubleshoot, authenticate, and protect distributed applications.

### Observability

|Topics|
|---|
|Structured logging|
|Centralized logging|
|Correlation IDs|
|Distributed tracing|
|OpenTelemetry|
|Metrics|
|RED method|
|USE method|
|Prometheus|
|Grafana|
|Loki|
|Trace context propagation|
|Service-level indicators|
|Service-level objectives|
|Service-level agreements|
|Alerting|
|Incident investigation|

### Security

|Topics|
|---|
|Service-to-service authentication|
|Authorization|
|OAuth 2.0|
|OpenID Connect|
|JWT|
|Mutual TLS|
|Zero Trust|
|Workload identity|
|Certificate management|
|Certificate rotation|
|Secrets management|
|Key rotation|
|RBAC|
|ABAC|
|Policy-based access control|
|Audit logging|
|Replay attack prevention|
|Supply-chain security|

**Implementation:** Observable and secured microservices platform.

## Domain 15 — Chaos Engineering and Reliability

**Objective:** Validate whether a distributed system actually behaves correctly under failure.

|Topics|
|---|
|Chaos engineering principles|
|Fault injection|
|Network latency injection|
|Packet loss|
|Packet duplication|
|Network partitions|
|Process termination|
|Container termination|
|CPU stress|
|Memory pressure|
|Disk failure simulation|
|Dependency failure|
|Load testing|
|Stress testing|
|Soak testing|
|Spike testing|
|Capacity planning|
|Failure recovery|
|Graceful degradation|
|Error budgets|
|Reliability testing|
|Disaster recovery testing|
|Game days|
|Incident analysis|
|Postmortems|

**Implementation:** Automated chaos-testing environment for your Wallet platform.

---
# Domain 16 — Monolith to Microservices Decomposition

**Objective:** Learn how to identify service boundaries in an existing monolith and incrementally extract independently deployable services without disrupting business operations.

## Curriculum

|Milestone|Topic|What we'll implement|
|--:|---|---|
|1|Monolithic Architecture|Understand layered monoliths and their limitations.|
|2|Modular Monolith|Organize a monolith into well-defined internal modules.|
|3|Domain-Driven Design|Identify business domains and subdomains.|
|4|Bounded Contexts|Define independent domain boundaries.|
|5|Domain Analysis|Identify entities, aggregates, and business capabilities.|
|6|Dependency Analysis|Discover dependencies between modules.|
|7|Database Coupling|Identify shared tables and cross-module queries.|
|8|Domain Ownership|Assign data and business responsibility to modules.|
|9|Service Boundary Identification|Decide which modules should become independent services.|
|10|Strangler Fig Pattern|Gradually redirect functionality from monolith to new services.|
|11|Branch by Abstraction|Introduce interfaces to replace implementations safely.|
|12|Database Decomposition|Separate shared databases into service-owned databases.|
|13|Data Migration|Migrate existing data without losing consistency.|
|14|Change Data Capture|Synchronize data during migration where necessary.|
|15|Distributed Communication|Replace internal function calls with REST, gRPC, or messaging.|
|16|Anti-Corruption Layer|Protect new services from legacy domain models.|
|17|Distributed Transactions|Handle workflows previously protected by local ACID transactions.|
|18|Traffic Migration|Gradually move requests to extracted services.|
|19|Monolith Retirement|Remove migrated functionality and obsolete dependencies.|
|20|Decomposition Validation|Verify independent deployment, scaling, and data ownership.|
## Important: Patterns you'll learn in this domain

|Pattern|Purpose|
|---|---|
|Strangler Fig|Incrementally replace monolithic functionality.|
|Branch by Abstraction|Replace implementations without disrupting callers.|
|Anti-Corruption Layer|Protect new domain models from legacy models.|
|Modular Monolith|Establish boundaries before extracting services.|
|Database per Service|Establish independent data ownership.|
|Change Data Capture|Synchronize data during migration.|
|Parallel Run|Compare old and new implementations.|
|Expand-Contract|Make backward-compatible database and API changes.|

>[!Note] Microservice building
>Don't start by splitting Monolith into services. Start by identifying business boundaries, ownership, and dependencies. Then extract services where the benefits justify the distributed-systems complexity.
# 3. Five Major Engineering Projects

The 15 domains should not become 15 disconnected tutorials. They should converge into five substantial projects.

|Project|What you'll build|Major concepts|
|---|---|---|
|1. Distributed Key-Value Store|Multi-node replicated database|Raft, Paxos, quorum, WAL, snapshots, consistency|
|2. Distributed Cache|Multi-node cache|Consistent hashing, gossip, replication, CRDTs|
|3. Distributed Message Broker|Event streaming system|Partitions, consumer groups, offsets, replay, delivery guarantees|
|4. Distributed Job Scheduler|Multi-worker execution system|Leader election, leases, work stealing, retries, resource scheduling|
|5. Production Wallet Platform|Production-style microservices application|Saga, Outbox, CQRS, resilience, security, observability, Kubernetes|

### Tech Stack

|Technology|Purpose|
|---|---|
|Go|Distributed algorithms, nodes, networking, workers|
|Java / Spring Boot|Enterprise microservices|
|PostgreSQL|Persistent storage and transactions|
|Redis|Caching and coordination experiments|
|Kafka / RabbitMQ|Messaging|
|Docker|Process isolation|
|K3s|Kubernetes deployment|
|Nginx / Traefik|Traffic routing|
|Prometheus / Grafana|Metrics and dashboards|
|OpenTelemetry|Distributed tracing|
|Loki|Centralized logs|
|k6|Load testing|
|Toxiproxy|Network failure simulation|

---

# 4. Measure Completion

A domain is not complete merely because you've implemented its happy path.

Use these four completion levels:

|Level|Requirement|
|---|---|
|L1 — Understand|Explain the problem and underlying theory.|
|L2 — Implement|Build a working implementation.|
|L3 — Break|Introduce failures and reproduce edge cases.|
|L4 — Engineer|Explain trade-offs, limitations, and production applications.|

For example, completing Raft means more than electing a leader. You should be able to explain what happens when:

- The leader crashes.
- Two nodes become partitioned.
- A follower misses several log entries.
- A node restarts with persisted state.
- A new node joins the cluster.
- A majority of nodes becomes unavailable.

---

# Mapping books to all 16 milestones

1	Distributed Systems Fundamentals	Distributed Systems + DDIA
2	Distributed Clocks and Ordering	Distributed Systems + DDIA
3	Coordination and Leader Election	Distributed Systems
4	Consensus Algorithms	DDIA + Distributed Systems
5	Replication and Consistency	DDIA + Database Internals
6	Distributed Data Structures	Distributed Systems + DDIA
7	Distributed Storage Engines	Database Internals
8	Distributed Transactions	DDIA + Database Internals
9	Messaging and Stream Processing	DDIA
10	Microservices Architecture	Designing Distributed Systems + Monolith to Microservices
11	Resilience Engineering	Release It! + Site Reliability Engineering
12	Distributed Scheduling	Designing Distributed Systems
13	Multi-Region Architecture	DDIA + Distributed Systems
14	Observability and Security	Site Reliability Engineering + Release It!
15	Chaos Engineering and Reliability	Release It! + Site Reliability Engineering
16	Monolith to Microservices Decomposition	Monolith to Microservices


This is a recommended reading map, not a claim that every topic is covered exhaustively by these books.
# Don't read all seven simultaneously
I'd use this sequence:
Order	Book	Purpose
1	Distributed Systems, 4th Edition	Build theoretical foundations
2	Designing Data-Intensive Applications, 2nd Edition	Understand real distributed data systems
3	Database Internals	Understand how storage engines work
4	Designing Distributed Systems, 2nd sEdition	Learn architectural patterns
5	Release It!	Engineer for failure
6	Monolith to Microservices	Learn incremental decomposition
7	Site Reliability Engineering, 2nd Edition	Learn production reliability


5. One important distinction
Books teach you the concepts. They don't automatically teach you how to engineer the systems.

## Advance Area to Explore
such as distributed machine learning, vector databases, distributed GPU scheduling, and large-scale inference engineering and  infrastructure.

