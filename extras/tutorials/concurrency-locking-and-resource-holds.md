# Concurrency, Row Locking & Resource Holding — Complete Deep-Dive & Architect Defense Guide

> **Purpose of this guide:** Explains **everything** about how `ParkingSimplified` prevents double-booking, how PostgreSQL `SELECT ... FOR UPDATE` works on our 50-slot pools, how the 5-minute payment hold works *without* holding database locks, every edge case (crashes, late payments, cross-category traffic, deadlocks), how it compares to Redis / Optimistic Locking / `SKIP LOCKED` / Exclusion Constraints, and **12 tough Architect/Evaluator Q&As** at the end.

---

## Course Outline

1. **Topic 1: The Two Completely Separate Layers of "Holding Resources"**
2. **Topic 2: Why Concurrency Fails Without Locking (TOCTOU Race Condition)**
3. **Topic 3: Millisecond-by-Millisecond Walkthrough of `create_booking()`**
4. **Topic 4: Deadlock Prevention & Connection Pool Safety**
5. **Topic 5: The 5-Minute Logical Payment Hold, Zero-Cron Expiry & Failure Edge Cases**
6. **Topic 6: Comparing Alternatives (Optimistic Locking, Redis, `SKIP LOCKED`, `EXCLUDE USING GIST`, Advisory Locks)**
7. **Topic 7: Real Measured Proof (Concurrency Tests & 100-User Load Benchmark)**
8. **Topic 8: Architect & Evaluator Q&A Playbook (12 Tough Questions & Defenses)**

---

## Topic 1: The Two Completely Separate Layers of "Holding Resources"

The **#1 mistake** people make when explaining this system is confusing the **database row lock** with the **5-minute payment hold**. They are two completely different mechanisms:

| Mechanism | Duration | Where It Lives | What It Protects | Blocks Other Users? |
| :--- | :---: | :--- | :--- | :--- |
| **1. Database Row Lock (`SELECT ... FOR UPDATE`)** | **~5 – 15 milliseconds** | PostgreSQL transaction in `parking_db` | Prevents two simultaneous requests from picking the same slot (`C01`) at the same millisecond | Briefly serializes competing `POST /bookings` for the **same category** (`CAR`/`BIKE` + `EV`/`Non-EV`) for ~5–15 ms. **Never** blocks `GET` reads or other categories! |
| **2. Logical Payment Hold (`status="PAYMENT_PENDING"`)** | **5 minutes** (`hold_expires_at`) | A normal committed row in `bookings` table | Reserves the **1 assigned slot** (e.g. `C01`) while the user completes UPI/Card/Wallet checkout | **Holds ZERO database locks!** Only `C01` is treated as occupied for that time window; slots `C02–C50` remain 100% free! |

> **Key Takeaway to Remember:**
> * We lock **50 rows (`C01–C50`)** for **~10 milliseconds** just to pick 1 free slot safely.
> * We hold **1 slot (`C01`)** for **5 minutes** using a normal committed row (`PAYMENT_PENDING`) while the user pays.

---

## Topic 2: Why Concurrency Fails Without Locking (TOCTOU Race Condition)

**TOCTOU** = **Time-Of-Check to Time-Of-Use**.
Suppose only 1 slot (`C51`) is free for `10:00–12:00`, and User A and User B click **Book** at the exact same millisecond **without `FOR UPDATE`**:

```mermaid
sequenceDiagram
    autonumber
    participant A as User A Request
    participant DB as PostgreSQL (NO LOCK)
    participant B as User B Request

    A->>DB: Check occupied slots for 10:00-12:00
    B->>DB: Check occupied slots for 10:00-12:00
    DB-->>A: Occupied = {} -> C51 is FREE!
    DB-->>B: Occupied = {} -> C51 is FREE!
    A->>DB: INSERT Booking (slot=C51, user=A) & COMMIT
    B->>DB: INSERT Booking (slot=C51, user=B) & COMMIT
    Note over DB: CORRUPTION! Both A and B booked C51 for 10:00-12:00!
```

Why didn't a simple `UNIQUE(slot_id, booking_date)` constraint solve this?
* Because **multiple bookings CAN share the same `slot_id` and `booking_date`**!
  * User A can book `C51` for `09:00–11:00` and User B can book `C51` for `11:00–13:00` on the same day.
  * A cancelled or expired booking for `C51` at `10:00–12:00` can also be re-booked by someone else!
* Therefore, we need a **serialized check-then-insert** across the compatible slot pool.

---

## Topic 3: Millisecond-by-Millisecond Walkthrough of `create_booking()`

Look at the exact execution order in [services/parking-service/app/api/v1/parking.py](file:///c:/Users/skamalud/OneDrive%20-%20Capgemini/Documents/ParkingSimplified/services/parking-service/app/api/v1/parking.py#L139-L255):

### Phase 1: BEFORE Any Database Lock (Lines 150–160)
```python
validate_booking_interval(payload.date, payload.start_time, payload.end_time, now)
vehicle = vehicle_client.get_owned_vehicle(
    vehicle_id=payload.vehicle_id,
    bearer_token=auth.raw_token,
)
validate_charging_compatibility(vehicle.is_ev, payload.requires_charging)
```
* **Lock state:** **NO DB lock held.**
* **Why this matters:** The network HTTP call to Vehicle Service (`:8002`, up to `3.0s` timeout) happens **before** touching PostgreSQL. Even if Vehicle Service is slow, zero PostgreSQL rows are locked!

---

### Phase 2: CRITICAL SECTION — Lock Held (~5–15 ms) (Lines 163–241)

```python
# Step 2: Acquire row locks on compatible category slots in deterministic order
slot_stmt = (
    select(ParkingSlot)
    .where(
        ParkingSlot.vehicle_type == vehicle.vehicle_type,
        ParkingSlot.is_charging_enabled.is_(payload.requires_charging),
    )
    .order_by(ParkingSlot.slot_number.asc())
)
if db.bind is not None and db.bind.dialect.name == "postgresql":
    slot_stmt = slot_stmt.with_for_update()

compatible_slots = list(db.execute(slot_stmt).scalars().all())
```

1. **Which rows get locked?** Only the rows matching `(vehicle_type, requires_charging)`:
   * Non-EV Car (`CAR`, `False`) $\rightarrow$ locks **`C01–C50`** (`50` rows)
   * EV Charging Car (`CAR`, `True`) $\rightarrow$ locks **`C51–C60`** (`10` rows)
   * Non-EV Bike (`BIKE`, `False`) $\rightarrow$ locks **`B01–B35`** (`35` rows)
   * EV Charging Bike (`BIKE`, `True`) $\rightarrow$ locks **`B36–B40`** (`5` rows)
2. **User Overlap Check (Lines 178–196):**
   * Checks if `auth.user_id` already has a `CONFIRMED` or unexpired `PAYMENT_PENDING` booking overlapping `[start_time, end_time)`.
   * If yes $\rightarrow$ calls **`db.rollback()`** (immediately releases all row locks!) and raises `409 USER_BOOKING_OVERLAP`.
   * *Bonus benefit:* Because this check runs *inside* the `FOR UPDATE` lock, even if the **same user double-clicks "Book" 4 times simultaneously**, the 4 requests serialize—request #1 succeeds and requests #2–#4 see the committed row and return `409 USER_BOOKING_OVERLAP`!
3. **Occupied Slots Check & First-Free Assignment (Lines 199–223):**
   * Queries `Booking.slot_id` where `slot_id IN compatible_slot_ids`, date matches, time intervals overlap (`start_time < req_end AND end_time > req_start`), and `_active_booking_filter(now_utc)` is true.
   * Picks the first slot not in `occupied_slot_ids` (`chosen_slot`).
   * If none $\rightarrow$ calls **`db.rollback()`** (immediately releases locks!) and raises `409 NO_PARKING_CAPACITY`.
4. **Insert Hold & Commit (Lines 225–241):**
   * Inserts `Booking(..., slot_id=chosen_slot.id, status="PAYMENT_PENDING", hold_expires_at=now_utc + 5 min)`.
   * Calls **`db.commit()`** $\rightarrow$ **ALL `FOR UPDATE` ROW LOCKS ARE IMMEDIATELY RELEASED!**

---

### Phase 3: AFTER Database Lock Is Released (Lines 245–255)
```python
payment_id = payment_client.create_payment(
    booking_id=booking.id,
    user_id=auth.user_id,
    amount=booking.amount,
    expires_at=hold_expires_at,
)
booking.payment_id = payment_id
db.commit()
return _to_booking_response(booking, chosen_slot.slot_number)
```
* **Lock state:** **NO `FOR UPDATE` lock held!**
* **Why this matters:** The HTTP call to Payment Service (`:8004`) happens *after* `db.commit()`. Other employees booking slots do **not** wait while Payment Service creates User A's payment!

---

### Visual Sequence: User A & User B (Same Category) vs. User C (Different Category)

```mermaid
sequenceDiagram
    autonumber
    participant A as User A (Non-EV Car)
    participant B as User B (Non-EV Car)
    participant C as User C (EV Bike)
    participant PG as PostgreSQL (parking_db)

    Note over A,C: All 3 already finished Vehicle Service HTTP check (no DB lock)

    par Category Isolation in Action
        A->>PG: SELECT C01..C50 FOR UPDATE
        PG-->>A: Locks C01..C50 acquired
    and
        C->>PG: SELECT B36..B40 FOR UPDATE
        PG-->>C: Locks B36..B40 acquired IMMEDIATELY (Zero blocking!)
    end

    B->>PG: SELECT C01..C50 FOR UPDATE
    Note over B,PG: User B waits ~5-15 ms for User A's COMMIT

    A->>PG: Check overlap & occupied -> Pick C01 -> INSERT Booking -> COMMIT
    Note over A,PG: Locks on C01..C50 RELEASED! (A now calls Payment Service outside lock)

    PG-->>B: Locks C01..C50 acquired!
    B->>PG: Sees A's committed C01 -> Picks C02 -> INSERT Booking -> COMMIT
    Note over B,PG: Locks on C01..C50 RELEASED! Zero double-booking!
```

### What Is Blocked vs. NOT Blocked While User A Holds `C01–C50`?

| Concurrent Operation | Blocked by User A's Lock on `C01–C50`? | Why |
| :--- | :---: | :--- |
| User B calling `POST /bookings` for **Non-EV Car** | **Waits ~5–15 ms** | Competes for `C01–C50` `FOR UPDATE` locks |
| User C calling `POST /bookings` for **EV Car (`C51–C60`)** | **NO (0 ms wait)** | Different rows (`C51–C60`) |
| User D calling `POST /bookings` for **Bike (`B01–B40`)** | **NO (0 ms wait)** | Different rows (`B01–B40`) |
| 100 users calling `GET /availability` or `GET /bookings` | **NO (0 ms wait)** | PostgreSQL MVCC lets normal `SELECT` queries read locked rows without waiting |

---

## Topic 4: Deadlock Prevention & Connection Pool Safety

### 4.1 Why PostgreSQL Deadlocks Are Mathematically Impossible Here
A database deadlock happens only when **Transaction 1 locks Row X then wants Row Y**, while **Transaction 2 locks Row Y then wants Row X** (a circular wait).

In [parking.py line 169](file:///c:/Users/skamalud/OneDrive%20-%20Capgemini/Documents/ParkingSimplified/services/parking-service/app/api/v1/parking.py#L169):
```python
.order_by(ParkingSlot.slot_number.asc())
.with_for_update()
```
Every transaction acquires row locks in the **exact same sorted order** (`C01` $\rightarrow$ `C02` $\rightarrow$ ... $\rightarrow$ `C50`).
* If Tx1 gets `C01` first, Tx2 blocks immediately at `C01` while holding **zero** other locks.
* Because no two transactions ever acquire locks in reverse order, **circular waits cannot happen**.

### 4.2 Why Threadpool vs. Connection-Pool Deadlock Is Also Prevented
During our 100-user load testing (`scripts/booking_load_check.py`), we actually caught and fixed a classic FastAPI + SQLAlchemy pool-starvation bug:
1. FastAPI runs sync `def` routes in AnyIO's threadpool (`CapacityLimiter(40)` = max 40 active threads).
2. With SQLAlchemy's default `QueuePool(pool_size=5, max_overflow=10)` (`15` connections), if finished routes held a DB connection waiting at the back of `CapacityLimiter(40)` to run `finally: db.close()`, 15 finished requests + 40 active threads deadlocked at $\ge 55$ concurrent requests.
3. **Our Fix (verified in `database.py` & `parking.py`):**
   * Configured `pool_size=20, max_overflow=25` (**`45` max DB connections $\ge$ `40` AnyIO threads**).
   * Removed redundant `db.refresh(booking)` after `db.commit()` (since `expire_on_commit=False` is already set) and added explicit `db.rollback()` before raising `409` errors so connections release immediately.

---

## Topic 5: The 5-Minute Logical Payment Hold, Zero-Cron Expiry & Failure Edge Cases

### 5.1 How the 5-Minute Hold Works Without Cron Jobs or Celery
Once `create_booking` commits a booking row with `status = "PAYMENT_PENDING"` and `hold_expires_at = now_utc + 5 minutes`:

1. **Real-Time Slot Freeing (`_active_booking_filter` in [parking.py lines 40–44](file:///c:/Users/skamalud/OneDrive%20-%20Capgemini/Documents/ParkingSimplified/services/parking-service/app/api/v1/parking.py#L40-L44)):**
   ```python
   def _active_booking_filter(now_utc: datetime):
       return or_(
           Booking.status == "CONFIRMED",
           and_(Booking.status == "PAYMENT_PENDING", Booking.hold_expires_at > now_utc),
       )
   ```
   * **At minute `4:59`:** `hold_expires_at > now_utc` is `True` $\rightarrow$ `C01` counts as **occupied** (protected for User A).
   * **At minute `5:01`:** `hold_expires_at > now_utc` is `False` $\rightarrow$ `C01` **instantly becomes free** for User B on the very next `GET /availability` or `POST /bookings`, even though no background cron job ran!
2. **Lazy Status Materialization (`_expire_stale_holds` in [parking.py lines 71–78](file:///c:/Users/skamalud/OneDrive%20-%20Capgemini/Documents/ParkingSimplified/services/parking-service/app/api/v1/parking.py#L71-L78)):**
   * Whenever a user views `GET /bookings`, `GET /bookings/{id}`, or tries to cancel, stale `PAYMENT_PENDING` rows with `hold_expires_at <= now_utc` are cleanly updated in PostgreSQL to `status = "EXPIRED"`.

### 5.2 Edge Case 1: Late Payment Callback ("No Resurrection" Rule)
**What if User A clicks "Pay" at minute `4:59`, Payment Service finishes at `5:02`, and meanwhile User B already booked `C01` at `5:01`?**

Look at [services/parking-service/app/api/internal.py lines 65–82](file:///c:/Users/skamalud/OneDrive%20-%20Capgemini/Documents/ParkingSimplified/services/parking-service/app/api/internal.py#L65-L82):
```python
if booking.status == "EXPIRED":
    return PaymentResultResponse(booking_id=booking.id, status="EXPIRED", result="EXPIRED_NO_RESURRECTION")

hold_expired = booking.hold_expires_at is None or as_utc(booking.hold_expires_at) <= now_utc
if hold_expired or payload.status == "FAILED":
    booking.status = "EXPIRED"
else:
    booking.status = "CONFIRMED"
```
* Parking Service **refuses to resurrect** an expired hold into `CONFIRMED`!
* It transitions User A's booking to `EXPIRED` (`EXPIRED_NO_RESURRECTION`), protecting User B's new booking on `C01` from double-occupancy. *(In a real banking gateway, that mismatch triggers an automated refund workflow.)*

### 5.3 Edge Case 2: Payment Service Fails (`503`) AFTER Step 5 `db.commit()`
**What if Parking Service inserts the `PAYMENT_PENDING` booking and commits at line 241, and then Payment Service (`:8004`) is down and returns `503` at line 245?**
* Because `db.commit()` already ran, the `FOR UPDATE` lock is **NOT stuck**—it was already released!
* The user immediately receives `503 PAYMENT_SERVICE_UNAVAILABLE`.
* The orphan `PAYMENT_PENDING` row (`payment_id=None`) automatically stops blocking the slot after `hold_expires_at` (5 minutes) via `_active_booking_filter`—so it never leaks capacity permanently. *(As a future enhancement, we could also immediately mark `booking.status = "EXPIRED"` in an `except AppError:` block before re-raising `503` so the slot frees in 0 seconds instead of 5 minutes.)*

---

## Topic 6: Comparing Alternatives (And Why We Chose Category `FOR UPDATE`)

An architect will often ask: *"Why didn't you use Approach X instead?"* Here is the exact engineering comparison:

| Approach | How It Works | Pros | Why We Did / Didn't Use It in `ParkingSimplified` |
| :--- | :--- | :--- | :--- |
| **1. Pessimistic `SELECT ... FOR UPDATE` on Category Slots *(Our Choice)*** | Locks matching `parking_slots` rows (`C01–C50`) for ~10 ms during check-and-insert. | 100% double-booking proof, zero retry storms, zero deadlocks (`ORDER BY`), zero extra infra (uses existing PostgreSQL), handles both slot-capacity AND same-user overlap atomically. | **Best fit** for a 100-slot corporate parking lot (~31 bookings/sec proven on 1 worker). |
| **2. PostgreSQL Advisory Lock (`pg_advisory_xact_lock`)** | Locks a virtual integer hash of `(vehicle_type, requires_charging, booking_date)` per transaction. | Separates locks by **date** (bookings for today don't wait 10 ms on bookings for tomorrow). | Great future optimization if 1,000+ req/s hit multiple dates at once; slightly less standard/readable than ORM `with_for_update()`. |
| **3. `SELECT ... FOR UPDATE SKIP LOCKED`** | Skips rows locked by another transaction instead of waiting. | Awesome for job queues where each row is consumed once. | **Wrong fit here!** Two users booking *different hours* (`09:00–10:00` vs `14:00–15:00`) share the *same* `parking_slots` row (`C01`). Skipping `C01` would cause false `NO_PARKING_CAPACITY` rejections when `C01` is actually free for `14:00–15:00`! |
| **4. Optimistic Locking (`version` column + retry loop)** | Reads rows without locking, updates `WHERE version = old_version`, retries on conflict. | Zero DB lock waiting when conflicts are rare. | Under high contention (100 users racing for the same slots), causes **retry storms** (dozens of wasted failed transactions) and cannot easily prevent two inserts into `bookings` from both picking `C01` without a unique/exclusion constraint anyway. |
| **5. PostgreSQL Exclusion Constraint (`EXCLUDE USING GIST`)** | Database-level range index preventing overlapping `(slot_id, tsrange(start, end))` rows. | Database enforces non-overlap unconditionally even across raw SQL inserts. | Great **defense-in-depth** layer, *but* requires `btree_gist` extension + custom partial index predicates (and you still need a retry loop if two threads pick `C01` when `C02` is free!). |
| **6. Redis Distributed Lock (`SETNX` / Redlock)** | Acquires a mutex key in Redis before running SQL. | Offloads lock coordination from DB. | Adds an entire extra distributed dependency (Redis) with clock-drift/lease-expiry failure modes when all parking state already lives in **one single PostgreSQL database (`parking_db`)**. |

---

## Topic 7: Real Measured Proof (Tests & 100-User Benchmark)

We verified this design with both automated unit/concurrency tests and live multi-service load tests:

1. **Automated PostgreSQL Concurrency Suite ([tests/test_pg_concurrency.py](file:///c:/Users/skamalud/OneDrive%20-%20Capgemini/Documents/ParkingSimplified/tests/test_pg_concurrency.py)):**
   * `test_pg_ev_bike_slot_race_no_double_allocation`: **10** simultaneous users race via `threading.Barrier(10)` for **5** EV Bike slots (`B36–B40`) $\rightarrow$ **5 succeed (`201`) with 5 unique slots, 5 rejected (`409 NO_PARKING_CAPACITY`)**, `0` duplicates.
   * `test_pg_same_user_simultaneous_overlap_serialized`: **1** user fires **4** simultaneous overlapping bookings $\rightarrow$ **1 succeeds (`201`), 3 rejected (`409 USER_BOOKING_OVERLAP`)**.
2. **Live 3-Service 100-User Write Benchmark ([scripts/booking_load_check.py](file:///c:/Users/skamalud/OneDrive%20-%20Capgemini/Documents/ParkingSimplified/scripts/booking_load_check.py)):**
   * **Stage 20 (`20` simultaneous distinct users):** `{201: 20}`, **`0` duplicates**, `0.692 s` (`28.9 req/s`).
   * **Stage 50 (`50` simultaneous distinct users):** `{201: 50}`, **`0` duplicates**, `2.457 s` (`20.4 req/s`).
   * **Stage 100 (`100` simultaneous distinct users against 50 free slots):** **`{201: 50, 409: 50}`** (`NO_PARKING_CAPACITY`), **`0` timeouts**, **`0` duplicates**, `3.190 s` (**`31.3 req/s`**).

---

## Topic 8: Architect & Evaluator Q&A Playbook (12 Tough Questions & Defenses)

### Q1: *"Why are you locking all 50 car slots (`C01–C50`) when User A only needs 1 slot? Isn't that coarse-grained locking?"*
> **"Yes, it is intentionally category-level pessimistic locking—and for two strong reasons: (1) our API auto-assigns the first free compatible slot instead of making the user pick a slot ID, so we must serialize slot selection across that category pool to eliminate TOCTOU double-booking; and (2) the lock is only held for ~5–15 milliseconds of local SQL (both Vehicle and Payment HTTP calls run outside the lock). In our live 100-user simultaneous load test across all 3 services, single-worker throughput was `31.3` full transactional bookings/sec (`3.19s` for 100 users) with zero duplicates—well above corporate office parking demand."**

### Q2: *"What if User A books 9–10 AM today and User B books 2–3 PM tomorrow (both Non-EV Cars)—do they block each other?"*
> **"Yes, briefly—for ~5–15 milliseconds—because the `FOR UPDATE` lock is on the `parking_slots` category rows rather than partitioned by date. For a corporate office lot (booking window is only today or tomorrow), a 10 ms serialization wait is invisible to users. If we ever needed thousands of concurrent bookings per second across many future dates, we could swap the `FOR UPDATE` on `parking_slots` for a PostgreSQL transaction-scoped advisory lock `pg_advisory_xact_lock(hash(vehicle_type, requires_charging, booking_date))` so different dates never contend at all."**

### Q3: *"Wait—if User A takes 4 minutes to complete UPI payment, are all 50 slots locked for 4 minutes?!"*
> **"No! Never confuse the DB lock with the 5-minute payment hold. The `FOR UPDATE` row lock is released immediately at `db.commit()` (line 241) in ~10 milliseconds. After that commit, User A's single assigned slot (say `C01`) is reserved logically by a committed `PAYMENT_PENDING` row with `hold_expires_at = now + 5 min`. Slots `C02–C50` are completely unlocked and immediately bookable by everyone else."**

### Q4: *"What if Vehicle Service or Payment Service hangs for 3 seconds during `create_booking`? Are the 50 slots locked during that network wait?"*
> **"No. In `parking.py`, `VehicleServiceClient.get_owned_vehicle()` runs at line 151 *before* `FOR UPDATE` (line 174), and `PaymentServiceClient.create_payment()` runs at line 245 *after* `db.commit()` (line 241). Neither external network call ever executes while PostgreSQL row locks are held."**

### Q5: *"What happens if Parking commits the `PAYMENT_PENDING` booking at line 241, and then Payment Service crashes (`503`) at line 245? Doesn't that leave a zombie booking?"*
> **"It returns `503 PAYMENT_SERVICE_UNAVAILABLE` cleanly without keeping any DB lock open, and because every `PAYMENT_PENDING` row has a 5-minute `hold_expires_at`, `_active_booking_filter` automatically ignores that orphan hold after 5 minutes—so capacity is never permanently leaked. As a clean follow-up enhancement, we can catch `AppError` around `create_payment()` and immediately set `booking.status = 'EXPIRED'` so the slot frees instantly instead of waiting 5 minutes."**

### Q6: *"Can two concurrent `POST /bookings` requests deadlock in PostgreSQL?"*
> **"No. Because `slot_stmt` always includes `.order_by(ParkingSlot.slot_number.asc())` before `.with_for_update()`, every transaction acquires row locks in the exact same deterministic ascending order (`C01 → C02 → ... → C50`). Since two transactions can never acquire locks in opposite orders, a circular wait (deadlock) cannot occur."**

### Q7: *"While User A holds `FOR UPDATE` on `C01–C50`, are `GET /availability` and `GET /bookings` blocked?"*
> **"No. PostgreSQL uses MVCC (Multi-Version Concurrency Control), where readers never block writers and writers never block readers. Only another `SELECT ... FOR UPDATE` or `UPDATE/DELETE` on those same `parking_slots` rows waits—normal `SELECT` queries read immediately."**

### Q8: *"Why didn't you use `SELECT ... FOR UPDATE SKIP LOCKED` to avoid waiting?"*
> **"`SKIP LOCKED` works great for job queues where each row represents one single job consumed once. Here, `parking_slots` row `C01` represents a physical bay shared across *many* time intervals (e.g., `09:00–10:00` and `14:00–15:00`). If User A is booking `09:00–10:00` and User B uses `SKIP LOCKED` for `14:00–15:00`, User B would skip `C01` and falsely get `NO_PARKING_CAPACITY` even though `C01` is actually free at `14:00–15:00`!"**

### Q9: *"Why not use Redis distributed locks (`SETNX` / Redlock)?"*
> **"Because all parking slots and bookings live in a single authoritative PostgreSQL database (`parking_db`). PostgreSQL's ACID transactional `FOR UPDATE` locks are automatically tied to the transaction lifecycle—if a Python worker crashes mid-request, PostgreSQL automatically rolls back and releases the lock instantly. Adding Redis would introduce an extra infrastructure dependency and distributed lock failure modes (TTL expiry while GC-paused, split-brain) for zero gain."**

### Q10: *"Why not use Optimistic Locking or a PostgreSQL `EXCLUDE USING GIST` constraint instead?"*
> **"Under burst contention (50–100 users racing at 9:00 AM), optimistic locking causes retry storms because dozens of threads pick `C01`, collide, and fail/retry repeatedly. A PostgreSQL `EXCLUDE USING GIST` constraint on `(slot_id, tsrange)` is a great defense-in-depth safeguard at the schema level, but even with it you still need either `FOR UPDATE` or an application retry loop so User B falls back to `C02` instead of failing with an IntegrityError when User A takes `C01`."**

### Q11: *"What if User A's hold expires at minute 5:00, User B books `C01` at 5:01, and User A's delayed payment `SUCCESS` callback arrives at 5:02?"*
> **"Our `apply_payment_result` endpoint in `internal.py` enforces a strict `EXPIRED_NO_RESURRECTION` invariant: it checks `as_utc(booking.hold_expires_at) <= now_utc` before confirming. Even if `payload.status == 'SUCCESS'`, a late callback transitions User A's booking to `EXPIRED` rather than `CONFIRMED`, guaranteeing User B's new booking on `C01` is never double-booked."**

### Q12: *"How do you know this actually works under real concurrency and isn't just theory?"*
> **"We proved it in two layers against real PostgreSQL: (1) `tests/test_pg_concurrency.py` uses `threading.Barrier` to prove 10 concurrent users racing for 5 EV bike slots yield exactly 5 unique bookings + 5 `409`s, and 4 simultaneous overlapping requests from 1 user yield exactly 1 booking + 3 `409`s; and (2) `scripts/booking_load_check.py` fired 100 simultaneous distinct users across all 3 live services (`8002`, `8003`, `8004`)—allocating all 50 slots (`201`) and rejecting 50 (`409`) in `3.19 seconds` with zero timeouts and zero duplicate slots."**
