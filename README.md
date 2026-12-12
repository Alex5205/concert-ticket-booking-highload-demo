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

---

## Live VPS Stress-Test Proof (Amsterdam, 100 Concurrent Threads)

Tested under a flash-sale burst of **1,000 concurrent booking requests** targeting **10 VIP seats** (`SELECT ... FOR UPDATE` + Redis idempotency + transactional outbox):

* **Sold (`201 Created`):** 10 / 10 VIP seats
* **Safely Rejected (`409 Conflict`):** 990 requests
* **Double Bookings:** **0 (Strict Zero)**

![Amsterdam VPS High-Load Benchmark](bench.jpg)


## Get the Full Production Starter Kit + System Design Guide

The complete commercial starter kit includes the full Java 21 / Spring Boot 3.4 source code, multi-stage `Dockerfile`, `docker-compose.yml`, Testcontainers concurrency suite, and the **`SYSTEM_DESIGN_AND_INTERVIEW_GUIDE.md`** (architecture deep-dive & Senior Java / System Design interview Q&A in English and Russian):

![System Design & Interview Guide Preview](guide-preview.png)


* **International Cards (Boosty EN — ~$25):** [Download Full Starter Kit on Boosty](https://boosty.to/neuropulse_dev/posts/2e27d4ab-3b5a-43ce-9b0f-fa9f0bd4cbf6)
* **International Cards / Alternative Checkout (Lava.top — $25):** [Download Full Starter Kit on Lava.top](https://app.lava.top/products/43a72692-c2ec-459c-ac58-9f4c21401fde)
* **Для покупателей из РФ (Boosty RU — 1 990 ₽):** [Скачать полный исходник + гайд по System Design на Boosty](https://boosty.to/neuropulse_dev/posts/61a41cc6-843e-40ac-b34d-1ec16643e6a0)

*(Instant automated ZIP archive delivery right after payment.)*

---

### 🔥 Save $23 with the All-in-One Backend Bundle
Get **all 3 production-ready kits** (High-Load Concert Ticket Booking + Race-Condition Booking Service + Autonomous AI News Aggregator) for **$49** instead of $72:
👉 **[Get the All-in-One Java & AI Backend Bundle ($49)](https://app.lava.top/products/b59a212d-d4aa-4a18-9c2b-e0f2c43be58e)**
