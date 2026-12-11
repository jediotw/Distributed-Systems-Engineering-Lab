# Distributed Systems Engineering Lab

> From first principles to production-grade distributed systems.

A hands-on engineering laboratory for understanding, implementing, breaking, and analyzing distributed systems.

This repository explores distributed systems through practical implementations of algorithms, protocols, architectural patterns, storage engines, messaging systems, and production infrastructure.

The primary objective is not merely to learn how distributed systems work, but to understand **why they work, where they fail, and how to engineer them reliably.**

---

## 🎯 Objectives

- Understand distributed systems from first principles.
- Implement fundamental distributed algorithms rather than hiding them behind libraries.
- Explore coordination, consensus, replication, and consistency.
- Understand how databases and distributed storage engines work internally.
- Build messaging systems, distributed caches, and job schedulers.
- Learn how monolithic applications evolve into microservices.
- Apply distributed systems patterns to real-world applications.
- Simulate network failures, node crashes, message loss, and partial failures.
- Develop production engineering skills around observability, security, scalability, and reliability.

---

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| Go | Distributed algorithms, networking, and infrastructure |
| Java / Spring Boot | Enterprise microservices |
| PostgreSQL | Persistent storage and transactions |
| Redis | Caching and coordination |
| Kafka / RabbitMQ | Messaging and event streaming |
| TCP / HTTP / gRPC | Network communication |
| Docker | Containerization |
| Kubernetes / K3s | Container orchestration |
| Nginx / Traefik | Reverse proxy and traffic routing |
| Prometheus | Metrics collection |
| Grafana | Monitoring and dashboards |
| OpenTelemetry | Distributed tracing |
| Loki | Centralized logging |
| k6 | Load and performance testing |
| Toxiproxy | Network failure simulation |

---

# 📚 Learning Roadmap

## 01. Distributed Systems Fundamentals

- Distributed vs centralized systems
- Partial failures
- Network latency and bandwidth
- Network partitions
- Message loss, duplication, and reordering
- Synchronous vs asynchronous systems
- Partial synchrony
- Clock skew and drift
- CAP theorem
- PACELC theorem
- FLP impossibility
- Safety and liveness
- Failure models
- End-to-end argument
- Fallacies of distributed computing

**Project:** Distributed system simulator.

## 02. Distributed Clocks and Ordering

- Physical clocks and NTP
- Lamport clocks
- Happened-before relationship
- Causal ordering
- Vector clocks
- Concurrent events
- Hybrid Logical Clocks
- Total ordering
- Causal broadcast

**Project:** Multi-node event-ordering simulator.

## 03. Coordination and Leader Election

- Heartbeats
- Failure detection
- Timeout-based detection
- Phi Accrual Failure Detector
- Bully Algorithm
- Ring Election Algorithm
- Distributed membership
- Gossip protocols
- Epidemic broadcast
- Distributed mutual exclusion
- Distributed locks
- Leases
- Fencing tokens
- Split-brain prevention

**Project:** Distributed coordination cluster.

## 04. Consensus Algorithms

- Consensus problem
- Majority voting
- Quorum intersection
- Paxos
- Multi-Paxos
- Raft
- Leader election
- Log replication
- Terms and epochs
- Commit index
- Persistent state
- Snapshots
- Log compaction
- Membership changes
- Byzantine Fault Tolerance
- PBFT fundamentals
- Zab
- Viewstamped Replication

**Project:** Raft-based replicated key-value store.

## 05. Replication and Consistency

- Primary-backup replication
- Synchronous and asynchronous replication
- Chain replication
- Leader-follower replication
- Multi-leader replication
- Active-active replication
- Quorum reads and writes
- Read repair
- Anti-entropy
- Hinted handoff
- Replication lag
- Linearizability
- Sequential consistency
- Causal consistency
- Eventual consistency
- Read-your-writes
- Monotonic reads and writes
- Session consistency
- Serializability

**Project:** Replicated database.

## 06. Distributed Data Structures

- Consistent hashing
- Virtual nodes
- Rendezvous hashing
- Distributed Hash Tables
- Chord
- Kademlia
- Bloom filters
- Counting Bloom filters
- HyperLogLog
- Count-Min Sketch
- CRDTs
- G-Counter
- PN-Counter
- G-Set
- OR-Set
- LWW-Register
- State-based and operation-based CRDTs

**Project:** Distributed cache and collaborative counter.

## 07. Distributed Storage Engines

- Storage engine fundamentals
- Page-based storage
- B-Trees and B+ Trees
- LSM Trees
- Memtables
- SSTables
- Write-Ahead Logging
- Checkpoints
- Snapshots
- Log compaction
- MVCC
- Buffer pools
- Indexing
- Crash recovery
- Data durability

**Project:** Miniature key-value storage engine.

## 08. Distributed Transactions

- ACID
- Transaction isolation
- Read committed
- Repeatable read
- Serializable isolation
- Optimistic concurrency control
- Pessimistic concurrency control
- Two-Phase Commit
- Three-Phase Commit
- Saga orchestration
- Saga choreography
- Compensating transactions
- Transactional Outbox
- Inbox pattern
- Idempotency
- Deduplication
- Delivery semantics
- Distributed deadlocks
- Transaction recovery

**Project:** Distributed wallet transfer system.

## 09. Messaging and Stream Processing

- Message queues
- Publish/Subscribe
- Event-driven architecture
- Kafka architecture
- RabbitMQ architecture
- Topics and partitions
- Partition assignment
- Consumer groups
- Consumer rebalancing
- Offset management
- Message ordering
- Dead Letter Queues
- Retry queues
- Event replay
- Event retention
- Stream processing
- Event time and processing time
- Windowing
- Watermarks
- Late-arriving events
- Stream joins

**Project:** Distributed message broker and event processor.

## 10. Microservices Architecture

- Monolith vs microservices
- Domain-Driven Design
- Bounded Contexts
- Service boundaries
- Database per Service
- API Gateway
- Backend for Frontend
- Service discovery
- REST and gRPC
- Synchronous and asynchronous communication
- Event-driven architecture
- CQRS
- Event sourcing
- Saga
- Outbox
- Sidecar
- Ambassador
- Adapter
- Service mesh
- Strangler Fig
- Anti-Corruption Layer
- Shared-nothing architecture
- Modular monolith

**Project:** Production-style Wallet Microservices platform.

## 11. Resilience Engineering

- Timeouts
- Retries
- Exponential backoff
- Jitter
- Circuit breakers
- Bulkheads
- Fallbacks
- Rate limiting
- Token bucket
- Leaky bucket
- Backpressure
- Load shedding
- Graceful degradation
- Connection pooling
- Resource isolation
- Retry storms
- Cascading failures
- Adaptive concurrency
- Load balancing
- Power of Two Choices

**Project:** Fault-tolerant microservices.

## 12. Distributed Scheduling

- Distributed task scheduling
- Job queues
- Worker pools
- Work stealing
- Task leasing
- Leader-based scheduling
- Priority scheduling
- Fair scheduling
- Task dependencies
- DAG scheduling
- Task retries
- Delayed and periodic jobs
- Duplicate task execution
- Task checkpoints
- Resource allocation
- CPU, memory, and GPU scheduling
- Scheduler failover
- Job recovery

**Project:** Distributed job scheduler.

## 13. Multi-Region Architecture

- Single-region architecture
- Active-passive architecture
- Active-active architecture
- Geo-replication
- Cross-region replication
- Global load balancing
- Geo-routing
- Regional failover
- Disaster recovery
- Recovery Point Objective
- Recovery Time Objective
- Data locality
- WAN latency
- Cross-region consistency
- Conflict resolution
- Region isolation
- Multi-region quorum
- Data residency
- Regional capacity planning

**Project:** Multi-region distributed application simulator.

## 14. Observability and Security

### Observability

- Structured logging
- Centralized logging
- Correlation IDs
- Distributed tracing
- OpenTelemetry
- Metrics
- RED method
- USE method
- Prometheus
- Grafana
- Loki
- Trace context propagation
- SLI, SLO, and SLA
- Alerting
- Incident investigation

### Security

- Service-to-service authentication
- Authorization
- OAuth 2.0
- OpenID Connect
- JWT
- Mutual TLS
- Zero Trust
- Workload identity
- Certificate management and rotation
- Secrets management
- Key rotation
- RBAC and ABAC
- Policy-based access control
- Audit logging
- Replay attack prevention
- Supply-chain security

**Project:** Observable and secured microservices platform.

## 15. Chaos Engineering and Reliability

- Chaos engineering principles
- Fault injection
- Network latency injection
- Packet loss and duplication
- Network partitions
- Process termination
- Container termination
- CPU stress
- Memory pressure
- Disk failure simulation
- Dependency failure
- Load testing
- Stress testing
- Soak testing
- Spike testing
- Capacity planning
- Failure recovery
- Graceful degradation
- Error budgets
- Reliability testing
- Disaster recovery testing
- Game days
- Incident analysis
- Postmortems

**Project:** Automated chaos-testing environment.

## 16. Monolith to Microservices Decomposition

- Monolithic architecture
- Modular monolith
- Domain-Driven Design
- Bounded Contexts
- Domain analysis
- Dependency analysis
- Database coupling
- Domain ownership
- Service boundary identification
- Strangler Fig pattern
- Branch by Abstraction
- Database decomposition
- Data migration
- Change Data Capture
- Distributed communication
- Anti-Corruption Layer
- Distributed transactions
- Traffic migration
- Parallel run
- Expand-Contract pattern
- Monolith retirement
- Decomposition validation

**Project:** Incrementally transform a monolithic wallet application into independently deployable microservices.

---

# 🏗️ Major Engineering Projects

The roadmap converges into five substantial engineering projects.

| # | Project | Primary learning objectives |
|---|---|---|
| 1 | Distributed Key-Value Store | Raft, consensus, replication, quorum, WAL, snapshots |
| 2 | Distributed Cache | Consistent hashing, gossip, replication, CRDTs |
| 3 | Distributed Message Broker | Partitions, consumer groups, offsets, replay, delivery guarantees |
| 4 | Distributed Job Scheduler | Leader election, leases, work stealing, retries, resource scheduling |
| 5 | Production Wallet Platform | Microservices, Saga, Outbox, CQRS, resilience, security, Kubernetes |

---

# 🧪 Implementation Philosophy

Every milestone follows the same engineering cycle:

1. **Problem:** Identify the real-world problem.
2. **First Principles:** Understand why the problem exists.
3. **Theory:** Study the underlying algorithm or pattern.
4. **Architecture:** Design the solution.
5. **Implementation:** Build it from scratch where appropriate.
6. **Failure Injection:** Introduce failures deliberately.
7. **Observation:** Inspect logs, metrics, and system behavior.
8. **Analysis:** Understand trade-offs, limitations, and production applications.

### Completion Levels

| Level | Requirement |
|---|---|
| L1 — Understand | Explain the problem and underlying theory. |
| L2 — Implement | Build a working implementation. |
| L3 — Break | Reproduce failure scenarios and edge cases. |
| L4 — Engineer | Explain trade-offs, limitations, and production applications. |

A milestone is not complete just because the happy path works.

---

# 💻 Repository Structure

```text
distributed-systems-lab/
│
├── 01-fundamentals/
├── 02-clocks-and-ordering/
├── 03-coordination-and-election/
├── 04-consensus/
├── 05-replication-and-consistency/
├── 06-distributed-data-structures/
├── 07-storage-engines/
├── 08-distributed-transactions/
├── 09-messaging-and-stream-processing/
├── 10-microservices-architecture/
├── 11-resilience-engineering/
├── 12-distributed-scheduling/
├── 13-multi-region/
├── 14-observability-and-security/
├── 15-chaos-engineering/
├── 16-monolith-to-microservices/
│
├── projects/
│   ├── distributed-kv-store/
│   ├── distributed-cache/
│   ├── message-broker/
│   ├── distributed-job-scheduler/
│   └── wallet-platform/
│
├── docs/
│   ├── architecture/
│   ├── experiments/
│   └── notes/
│
└── README.md
```

Each milestone should include:

```text
milestone-name/
├── README.md
├── implementation/
├── experiments/
└── notes.md
```

---

# 📈 Progress Tracking

| Domain | Status |
|---|---|
| 01. Distributed Systems Fundamentals | Not Started |
| 02. Distributed Clocks and Ordering | Not Started |
| 03. Coordination and Leader Election | Not Started |
| 04. Consensus Algorithms | Not Started |
| 05. Replication and Consistency | Not Started |
| 06. Distributed Data Structures | Not Started |
| 07. Distributed Storage Engines | Not Started |
| 08. Distributed Transactions | Not Started |
| 09. Messaging and Stream Processing | Not Started |
| 10. Microservices Architecture | Not Started |
| 11. Resilience Engineering | Not Started |
| 12. Distributed Scheduling | Not Started |
| 13. Multi-Region Architecture | Not Started |
| 14. Observability and Security | Not Started |
| 15. Chaos Engineering and Reliability | Not Started |
| 16. Monolith to Microservices Decomposition | Not Started |

---

## 🌱 Guiding Principle

> Don't just learn how distributed systems work. Build them, break them, observe their failures, and understand why they behave the way they do.

**The ultimate goal:** Develop the engineering ability to design, implement, deploy, debug, and operate reliable distributed systems at scale.
