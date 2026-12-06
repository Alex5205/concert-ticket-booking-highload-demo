# High-Load Concert Ticket Booking System (Java 21 & Spring Boot 3.4)

Production-grade reference architecture for handling **flash-sale ticket booking spikes** without overselling, double charges, or lost events.

[![Java](https://shields.io)](https://openjdk.org)
[![Spring Boot](https://shields.io)](https://spring.io)
[![PostgreSQL](https://shields.io)](https://postgresql.org)
[![Redis](https://shields.io)](https://redis.io)

---

## Core Architectural Patterns Included

1. **Zero-Overselling Concurrency Control (`PESSIMISTIC_WRITE` + `SKIP LOCKED`)**
   - Row-level database locking in PostgreSQL guarantees that two concurrent buyers can never book the same seat during high-contention flash sales.
   - `FOR UPDATE SKIP LOCKED` prevents worker threads from blocking each other while polling available rows or outbox events.
2. **Double-Charge Protection (Redis Idempotency)**
   - Intercepts network retries and double-clicks via an atomic `Idempotency-Key` stored in Redis with TTL, guaranteeing strictly-once execution.
3. **Guaranteed Event Delivery (Transactional Outbox)**
   - Persists domain events (`TicketBookedEvent`) inside the exact same ACID transaction as the seat reservation, eliminating dual-write inconsistencies without 2PC.
4. **Stateless Security & API Docs**
   - Stateless JWT authentication ready for horizontal scaling behind a load balancer, plus interactive Swagger / OpenAPI 3 UI.
5. **Real Concurrency Integration Tests (`Testcontainers`)**
   - Multi-threaded stress tests spinning up real PostgreSQL and Redis Docker containers to verify 50+ simultaneous threads competing for a single seat.

---

## Request Flow Diagram

```text
Client (Idempotency-Key: UUID)
   │
   ▼
[Redis Idempotency Filter] ──(Duplicate Key)──► Return Cached Response
   │ (New Key)
   ▼
[Spring Boot 3.4 @Transactional]
   ├──► PostgreSQL: SELECT ... FOR UPDATE (PESSIMISTIC_WRITE) on Seat Row
   ├──► Update Seat Status -> RESERVED & Create Order
   └──► Insert Event into `outbox_events` Table (Same ACID Transaction)
   │
   ▼
[Outbox Relay Worker (FOR UPDATE SKIP LOCKED)] ──► Reliable Event Publishing
```

---

## Get the Full Production Starter Kit + System Design Guide

The complete commercial starter kit includes the full Java 21 / Spring Boot 3.4 source code, multi-stage `Dockerfile`, `docker-compose.yml`, Testcontainers concurrency suite, and the **`SYSTEM_DESIGN_AND_INTERVIEW_GUIDE.md`** (architecture deep-dive & Senior Java / System Design interview Q&A in English and Russian):

* **International Cards (Boosty EN — ~$25):** [Download Full Starter Kit on Boosty](https://boosty.to)
* **International Cards / Alternative Checkout (Lava.top — $25):** [Download Full Starter Kit on Lava.top](https://app.lava.top/products/43a72692-c2ec-459c-ac58-9f4c21401fde)
* **Для покупателей из РФ (Boosty RU — 1 990 ₽):** [Скачать полный исходник + гайд по System Design на Boosty](https://boosty.to)

*(Instant automated ZIP archive delivery right after payment.)*
