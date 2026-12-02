# Corporate Campus Parking & EV Slot Management
## Complete Project Reference Log

**Reference source:** `v3Simplified-main(1).zip` and `parking_architecture_v3.drawio`  
**Project type:** Backend microservices application  
**Primary framework:** FastAPI  
**Language:** Python  
**Database:** PostgreSQL  
**ORM:** SQLAlchemy 2.x  
**Inter-service HTTP client:** HTTPX  
**API documentation:** FastAPI OpenAPI / Swagger UI  

> **Source-of-truth note:** This document describes what is present in the supplied source archive. It distinguishes current implementation from earlier discussed design intentions and planned deployment work. It deliberately does not describe the test suite, since testing has been set aside for this project log.

---

# 1. Project overview

The Corporate Campus Parking & EV Slot Management System is intended to manage parking reservations for employees within a corporate campus. Employees authenticate, register their vehicles, check availability for a time interval, create a booking, and complete a simulated payment. The system allocates a compatible parking slot automatically.

The application is split into four independently runnable backend services:

| Service | Port | Responsibility | Database |
|---|---:|---|---|
| User/Auth Service | 8001 | Employee identity, corporate email verification, JWT issuance and profile | `user_db` |
| Vehicle Service | 8002 | Vehicle registration, ownership, retrieval and deactivation | `vehicle_db` |
| Parking Service | 8003 | Availability, booking validation, slot allocation, booking lifecycle and payment coordination | `parking_db` |
| Payment Service | 8004 | Payment record creation, simulated processing and callback to Parking | `payment_db` |

Parking is the central business coordinator. It checks the employee's vehicle by calling Vehicle Service, allocates a parking slot using its own database, asks Payment Service to create a pending payment, and later receives the payment result through an internal callback.

The source archive is a backend monorepo. It does not contain the frontend implementation.

# 2. Architecture and communication

## 2.1 High-level architecture

```text
                         Client / Web Frontend
                                  |
                         Authorization: Bearer JWT
                                  |
              +-------------------+--------------------+
              |                   |                    |
              v                   v                    v
       User/Auth Service   Vehicle Service       Parking Service
           :8001               :8002                  :8003
              |                   ^                    |
              v                   |                    |
           user_db       GET vehicle by ID              |
                              User JWT forwarded         |
                                                       |
                                          Create pending payment
                                           Internal service token
                                                       |
                                                       v
                                                Payment Service
                                                     :8004
                                                       |
                                                       v
                                                   payment_db

                                          Payment result callback
                                           Internal service token
                                                       |
                                                       v
                                                Parking Service
                                          Update booking status
```

The current architecture diagram shows the client communicating directly with the four services. It does not show an API Gateway, Nginx reverse proxy, or separate gateway service. The code archive also contains no gateway implementation or gateway configuration.

## 2.2 Database-per-service pattern

Each microservice owns its database:

- User/Auth Service reads and writes `user_db` only.
- Vehicle Service reads and writes `vehicle_db` only.
- Parking Service reads and writes `parking_db` only.
- Payment Service reads and writes `payment_db` only.

Parking does not connect directly to `vehicle_db` or `payment_db`. It communicates with those services through HTTP APIs. This keeps database ownership inside each service and prevents other services from depending directly on its tables.

Some UUID values are stored across service databases as references, but they are not cross-database foreign keys. For example, a booking stores `vehicle_id` and `user_id`, while a payment stores `booking_id` and `user_id`. These references are coordinated through service APIs rather than database-level joins.

## 2.3 Service-to-service communication

The code uses synchronous HTTP requests through HTTPX.

### Parking → Vehicle

- Client class: `VehicleServiceClient`
- Source: `services/parking-service/app/services/clients.py`
- Request: `GET {VEHICLE_SERVICE_URL}/api/v1/vehicles/{vehicle_id}`
- Authentication: forwards the employee's original `Authorization: Bearer <JWT>` header.
- Purpose: retrieve a vehicle belonging to the authenticated employee.
- Timeout: 3 seconds.

Forwarding the user's JWT means Vehicle Service independently validates the user's token and checks vehicle ownership. Parking does not simply trust a vehicle ID supplied by the client.

### Parking → Payment

- Client class: `PaymentServiceClient`
- Source: `services/parking-service/app/services/clients.py`
- Request: `POST {PAYMENT_SERVICE_URL}/internal/v1/payments`
- Authentication: `X-Internal-Service-Token`
- Payload: booking ID, user ID, amount and payment expiry.
- Timeout: 3 seconds.
- Purpose: create a pending payment after Parking has created the booking hold.

### Payment → Parking

- Client class: `ParkingCallbackClient`
- Source: `services/payment-service/app/services/parking_callback.py`
- Request: `POST {PARKING_SERVICE_URL}/internal/v1/bookings/{booking_id}/payment-result`
- Authentication: `X-Internal-Service-Token`
- Payload: payment ID, payment status, transaction ID and processing timestamp.
- Timeout: 3 seconds.
- Purpose: tell Parking whether the payment succeeded or failed so Parking can update the booking.

The internal service token is separate from the employee JWT. The employee JWT represents the end user; the internal token represents an authorized internal service call.

## 2.4 JWT validation across services

The User/Auth Service creates a JWT signed with HS256. The token payload contains:

- `sub`: employee/user UUID
- `iat`: issued-at timestamp
- `exp`: expiration timestamp

The other three services use the same configured JWT secret and algorithm to validate the token and extract the UUID from `sub`.

The source defaults to:

- Algorithm: `HS256`
- Shared development secret: `super-secret-jwt-key-for-corporate-parking`
- User/Auth access-token lifetime: 60 minutes

The same secret must be configured consistently across services. If the signing service and validating services use different secrets or algorithms, the token will fail validation.

There is a small implementation difference in how identity is checked:

- User/Auth Service decodes the JWT and then loads the `User` record from `user_db`.
- Vehicle, Parking and Payment Services decode the JWT and extract the user UUID; they do not query `user_db` to confirm that the user still exists.

## 2.5 Common service structure

The services follow a similar FastAPI layout:

```text
services/<service-name>/
    app/
        api/
        core/
        models/
        schemas/
        services/       # where external/service helpers are needed
        main.py
    tests/              # present in source, omitted from this reference
    requirements.txt
    .env.example
```

The common responsibilities are:

- `main.py`: constructs the FastAPI application, registers routers and exception handlers, and handles startup.
- `core/config.py`: reads configuration from environment variables and `.env`.
- `core/database.py`: creates the SQLAlchemy engine, session factory, declarative base and `get_db` dependency.
- `core/security.py`: validates user JWTs and, where required, internal service tokens.
- `core/errors.py`: maps application errors and framework errors into a consistent JSON format.
- `models/`: SQLAlchemy database models.
- `schemas/`: Pydantic request and response schemas.
- `api/`: HTTP endpoints.

# 3. Database design

## 3.1 PostgreSQL databases and roles

The script `scripts/init_postgres.sql` creates four PostgreSQL roles and four databases:

| Role | Database | Default local password in script |
|---|---|---|
| `user_auth_user` | `user_db` | `user_auth_pass` |
| `vehicle_user` | `vehicle_db` | `vehicle_pass` |
| `parking_user` | `parking_db` | `parking_pass` |
| `payment_user` | `payment_db` | `payment_pass` |

The script:

1. Creates the four login roles.
2. Creates each database with its service role as owner.
3. Revokes database CONNECT privileges from `PUBLIC`.
4. Grants CONNECT to the corresponding service role.
5. Changes the `public` schema owner and grants schema privileges to that role.

The script comments specify running it as a PostgreSQL superuser, for example:

```bash
psql -U postgres -f scripts/init_postgres.sql
```

The passwords in the script and `.env.example` files are development placeholders. They should be replaced with strong secrets in a real deployment.

## 3.2 SQLAlchemy database setup

Each service has its own SQLAlchemy engine and session factory. The configuration is substantially the same:

- `pool_pre_ping=True`
- `pool_size=20`
- `max_overflow=25`
- `autocommit=False`
- `autoflush=False`
- `expire_on_commit=False`

`get_db()` creates a session, yields it to the FastAPI endpoint, and closes it in a `finally` block. This gives each request a session lifecycle managed by FastAPI dependency injection.

The models use SQLAlchemy's declarative mapping (`DeclarativeBase`, `Mapped`, `mapped_column`). UUID columns use PostgreSQL UUID types. Timestamps are generally created in UTC.

## 3.3 Database table inventory

| Database | Tables |
|---|---|
| `user_db` | `users`, `verification_codes` |
| `vehicle_db` | `vehicles` |
| `parking_db` | `parking_slots`, `bookings` |
| `payment_db` | `payments` |

### `user_db.users`

| Field | Meaning |
|---|---|
| `id` | UUID primary key |
| `email` | Employee email; unique and indexed |
| `name` | Optional employee display name |
| `created_at` | Creation timestamp |
| `updated_at` | Last-update timestamp |

### `user_db.verification_codes`

| Field | Meaning |
|---|---|
| `id` | UUID primary key |
| `email` | Email address for which the code was generated; indexed |
| `code` in Python / `code_hash` in database | Verification code column |
| `expires_at` | Code expiry timestamp |
| `attempt_count` | Integer field, default 0 |
| `consumed_at` | Timestamp set when code is consumed or superseded |
| `created_at` | Creation timestamp |

Implementation detail: although the mapped database column is named `code_hash`, the current OTP route assigns the raw generated OTP to the model's `code` attribute. The current source therefore does not hash the OTP before storing it. Also, `attempt_count` exists in the model but is not incremented or used to enforce an attempt limit in the shown route.

### `vehicle_db.vehicles`

| Field | Meaning |
|---|---|
| `id` | UUID primary key |
| `user_id` | Owner's user UUID; indexed, no cross-database FK |
| `vehicle_number` | Normalized registration number |
| `vehicle_type` | `CAR` or `BIKE` |
| `is_ev` | Whether the vehicle is electric |
| `is_active` | Whether the registration is active |
| `created_at` | Registration timestamp |

### `parking_db.parking_slots`

| Field | Meaning |
|---|---|
| `id` | UUID primary key |
| `slot_number` | Unique slot identifier, such as `C01` or `B01` |
| `vehicle_type` | `CAR` or `BIKE` |
| `is_charging_enabled` | Whether that slot supports charging |

There is no persistent `status` column on `parking_slots`. Availability is calculated from existing bookings for the requested date/time interval.

### `parking_db.bookings`

| Field | Meaning |
|---|---|
| `id` | UUID primary key |
| `user_id` | Employee who made the booking; indexed |
| `vehicle_id` | Vehicle UUID from Vehicle Service; no cross-database FK |
| `vehicle_number_snapshot` | Vehicle number copied at booking time |
| `vehicle_type_snapshot` | Vehicle type copied at booking time |
| `is_ev_snapshot` | EV flag copied at booking time |
| `slot_id` | FK to `parking_slots.id` inside `parking_db` |
| `booking_date` | Local booking date |
| `start_time` | Start time |
| `end_time` | End time |
| `requires_charging` | Whether the booking requests a charging slot |
| `status` | Booking state stored as a string |
| `amount` | Booking amount, numeric with two decimal places |
| `hold_expires_at` | Deadline for completing the payment hold |
| `payment_id` | Payment UUID from Payment Service; unique, nullable |
| `created_at` | Booking creation timestamp |
| `cancelled_at` | Cancellation timestamp, nullable |

The vehicle snapshot fields are important. Since Vehicle Service owns vehicle data in a separate database, Parking copies the relevant vehicle details when a booking is created. That preserves the vehicle details associated with the booking even if the employee later updates the registered vehicle.

### `payment_db.payments`

| Field | Meaning |
|---|---|
| `id` | UUID primary key |
| `booking_id` | Booking UUID; unique, no cross-database FK |
| `user_id` | Employee UUID; indexed |
| `amount` | Payment amount |
| `payment_method` | Optional method: `UPI`, `CARD` or `WALLET` |
| `status` | `PENDING`, `SUCCESS` or `FAILED` |
| `transaction_id` | Optional unique transaction reference |
| `expires_at` | Payment deadline |
| `created_at` | Payment creation timestamp |

## 3.4 Parking slot seed data

At Parking Service startup, `seed_default_slots()` inserts 100 slots if the `parking_slots` table is empty:

| Slot group | Count | Charging capability |
|---|---:|---|
| `C01`–`C50` | 50 | Normal car slots |
| `C51`–`C60` | 10 | Charging-enabled car slots |
| `B01`–`B35` | 35 | Normal bike slots |
| `B36`–`B40` | 5 | Charging-enabled bike slots |
| **Total** | **100** | **15 charging-enabled slots** |

The seed function first counts existing rows. If the count is greater than zero, it returns without adding more slots. It is a one-time initial seed, not a reconciliation process that fills any missing slots later.

# 4. User/Auth Service

## 4.1 Responsibility

User/Auth Service owns employee identity information and the login process. It validates the corporate email domain, generates an OTP, sends the OTP through the configured email sender, verifies the code, creates a user record on first successful verification, and issues a JWT.

It also provides endpoints to read and update the current employee's profile.

## 4.2 Authentication flow implemented in this archive

The actual source implements **corporate email OTP authentication**. It does not implement OAuth 2.0 / OpenID Connect or a corporate identity-provider redirect flow.

Default configuration:

- Corporate email domain: `company.com`
- OTP validity: 5 minutes
- Email sender mode: `console`
- Access-token lifetime: 60 minutes
- JWT algorithm: HS256

### OTP request

1. Client sends an email address.
2. Pydantic validates the email format using `EmailStr`.
3. The service strips whitespace and converts the email to lowercase.
4. It checks that the domain after the final `@` matches `COMPANY_EMAIL_DOMAIN`.
5. It marks previous unconsumed verification codes for that email as consumed.
6. It generates a six-digit code using Python's `secrets` module.
7. It stores a verification-code record with an expiry timestamp.
8. It calls the configured `EmailSender` implementation.

`ConsoleEmailSender` prints the OTP to the terminal in development. It explicitly raises an error if used when `ENVIRONMENT` is `production`. No SMTP or external email provider is configured in this source; any mode other than `console` raises `NotImplementedError`.

### OTP verification

1. Client sends email and six-digit code.
2. The service normalizes the email.
3. It selects the latest unconsumed verification code for that email.
4. It rejects the request if no active code exists, the code has expired, or the code does not match.
5. It marks the code consumed.
6. It finds the user by email; if no user exists, it creates one.
7. It commits the changes.
8. It creates a signed JWT with `sub`, `iat` and `exp` claims.
9. It returns the token and user profile.

The source does not currently implement OTP rate limiting or an attempt-count limit, despite the `attempt_count` model field. The code value is assigned raw to the mapped `code_hash` column, as noted in the database section.

## 4.3 User/Auth API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/api/v1/auth/company/send-code` | Request a corporate email OTP |
| `POST` | `/api/v1/auth/company/verify` | Verify OTP and receive JWT |
| `GET` | `/api/v1/users/me` | Get the authenticated user's profile |
| `PATCH` | `/api/v1/users/me` | Update the authenticated user's name |

### Request and response schemas

- `SendCodeRequest`: `email: EmailStr`
- `VerifyCodeRequest`: `email: EmailStr`, `code` constrained to six digits
- `UserProfile`: `id`, `email`, optional `name`
- `UpdateProfileRequest`: name between 1 and 100 characters
- `AuthTokenResponse`: access token, token type, expiry seconds and user profile

`get_current_user()` validates the Bearer JWT and then loads the user from `user_db`. The profile endpoints use this dependency so the client cannot choose another user's ID in the request body or URL.

# 5. Vehicle Service

## 5.1 Responsibility

Vehicle Service owns the employee's registered vehicles. It provides create, list, retrieve, update and deactivate operations. It is also called by Parking Service to verify that a vehicle belongs to the authenticated employee and is active.

The current implementation contains a dedicated `Vehicle` model and a `vehicles` table.

## 5.2 Vehicle information

A vehicle record contains:

- `id`: UUID
- `user_id`: owner UUID, extracted from the JWT
- `vehicle_number`: normalized registration number
- `vehicle_type`: `CAR` or `BIKE`
- `is_ev`: Boolean
- `is_active`: Boolean
- `created_at`: creation timestamp

The client does not provide the owner `user_id` as an authoritative value. The service derives it from the Bearer JWT.

## 5.3 Vehicle number normalization

The helper `normalize_vehicle_number()`:

1. Strips leading and trailing whitespace.
2. Removes internal whitespace and hyphens.
3. Converts the result to uppercase.
4. Validates against `^[A-Z0-9]{4,20}$`.

For example, a number entered as `mh 02 ab-1234` is normalized to `MH02AB1234`, then validated. The current rule accepts 4–20 uppercase alphanumeric characters after normalization; it does not enforce a detailed Indian RTO registration-number format.

## 5.4 Vehicle ownership and duplicate checks

All vehicle operations use the user UUID from the JWT.

- Listing returns only the current user's active vehicles.
- Retrieving a vehicle requires both the supplied vehicle ID and the current user's ID to match an active record.
- Updating a vehicle checks ownership and active status.
- Deactivation sets `is_active=False` instead of deleting the database row.
- An active vehicle number cannot be registered twice by the same user.
- The duplicate check is scoped to the same user and active records; a deactivated record is not treated as an active duplicate.

The duplicate rule is implemented in application code. The model does not declare a database-level unique constraint on the pair `(user_id, vehicle_number)`.

## 5.5 Vehicle API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/api/v1/vehicles` | Register a vehicle |
| `GET` | `/api/v1/vehicles` | List current user's active vehicles |
| `GET` | `/api/v1/vehicles/{vehicle_id}` | Retrieve one owned active vehicle |
| `PUT` | `/api/v1/vehicles/{vehicle_id}` | Replace/update vehicle details |
| `DELETE` | `/api/v1/vehicles/{vehicle_id}` | Soft-deactivate a vehicle |

`PUT` uses `VehicleUpdate`, which requires `vehicle_number`, `vehicle_type` and `is_ev`. It is not a partial update schema.

The Parking Service uses `GET /api/v1/vehicles/{vehicle_id}`. This is how it confirms that the requested vehicle exists, is active and belongs to the user represented by the forwarded JWT.

# 6. Parking Service

## 6.1 Responsibility

Parking Service owns the parking inventory and booking records. It contains the primary business rules for:

- Opening days and hours
- Booking date horizon
- Whole-hour time intervals
- Maximum booking duration
- Vehicle/slot compatibility
- EV charging compatibility
- Availability calculation
- User overlapping-booking prevention
- Automatic slot allocation
- Payment hold expiry
- Booking cancellation
- Applying payment callbacks

It coordinates with Vehicle and Payment Services but does not read their databases directly.

## 6.2 Slot categories and allocation

The current inventory has:

- 60 car slots: 50 normal and 10 charging-enabled
- 40 bike slots: 35 normal and 5 charging-enabled

The allocation query selects slots matching both:

- `ParkingSlot.vehicle_type == vehicle.vehicle_type`
- `ParkingSlot.is_charging_enabled == requires_charging`

Slots are ordered by `slot_number`, and the first compatible unoccupied slot is selected.

This means the current code uses an exact match between the booking's `requires_charging` value and the slot's `is_charging_enabled` value. A non-charging booking is allocated from non-charging-enabled slots; a charging booking is allocated from charging-enabled slots. The vehicle's `is_ev` value is checked to prevent a non-EV from requesting charging, but the actual slot query is based on vehicle type and `requires_charging`.

## 6.3 Booking business rules implemented in source

The rules are defined in `services/parking-service/app/services/rules.py`.

| Rule | Current implementation |
|---|---|
| Operating days | Monday through Saturday |
| Closed day | Sunday |
| Opening time | 07:00 |
| Closing time | 22:00 |
| Booking horizon | Today or tomorrow only |
| Start/end granularity | Whole-hour boundaries |
| Maximum duration | 12 hours |
| Start time | Must be strictly in the future |
| Standard rate | ₹10 per hour |
| Charging rate | ₹20 per hour |
| Payment hold | 5 minutes |

### Date restriction

A requested booking date must equal the local current date or the next local date. Any other date is rejected. If the date is Sunday, it is rejected.

### Time restriction

Start and end times must have zero minutes and seconds. The start must not be before 07:00, the end must not be after 22:00, and the end must be later than the start.

The duration is calculated in hours and cannot exceed 12 hours.

The booking start datetime must be strictly later than the current local time.

### Charging validation

`requires_charging=True` is rejected when the vehicle's `is_ev` value is false. A non-EV cannot request charging.

### Pricing

- Non-charging booking: `₹10 × number of hours`
- Charging booking: `₹20 × number of hours`

The amount is calculated using `Decimal`, and the booking table stores it in a numeric column with two decimal places.

## 6.4 Business timezone

Parking Service uses `BUSINESS_TIMEZONE`, whose default is `Asia/Kolkata`.

`get_now()` returns the current time in that timezone. The helper `as_utc()` converts timestamps to UTC for comparisons with UTC database timestamps such as `hold_expires_at`.

If the configured timezone cannot be loaded, the clock helper falls back to a fixed UTC+05:30 timezone.

The date and time of a booking are stored separately as a date and local time. Hold timestamps are timezone-aware datetimes.

## 6.5 Availability endpoint

**Endpoint:** `GET /api/v1/parking/availability`

Required query parameters:

- `date`
- `start_time`
- `end_time`
- `vehicle_id`
- `requires_charging`

Flow:

1. Validate the requested date and time interval.
2. Call Vehicle Service using the current user's forwarded Bearer JWT.
3. Check vehicle ownership and active state through Vehicle Service.
4. Reject charging if the vehicle is not an EV.
5. Query compatible slots by vehicle type and charging capability.
6. Find slots with an overlapping active booking for the same date and time interval.
7. Calculate available slots as compatible slot count minus occupied compatible slot count.
8. Return availability, count, vehicle type, EV status, charging request and hourly rate.

Overlapping intervals are detected using the conventional condition:

```text
existing_start < requested_end
AND
existing_end > requested_start
```

This treats a booking ending at 10:00 and another starting at 10:00 as non-overlapping.

The active-booking filter treats a booking as active when it is:

- `CONFIRMED`, or
- `PAYMENT_PENDING` with `hold_expires_at` later than the current time.

## 6.6 Create-booking endpoint

**Endpoint:** `POST /api/v1/parking/bookings`

Request fields:

- `vehicle_id`
- `date`
- `start_time`
- `end_time`
- `requires_charging` (defaults to false)

The booking creation flow is:

### Step 1 — Read authenticated identity

Parking's `get_auth_context()` validates the Bearer JWT and returns both:

- `user_id`: UUID extracted from JWT `sub`
- `raw_token`: original token string, used when calling Vehicle Service

### Step 2 — Validate booking interval

Parking checks the date, Sunday closure, operating hours, whole-hour boundaries, maximum duration and future start time.

### Step 3 — Validate vehicle

Parking calls Vehicle Service to retrieve the vehicle. Vehicle Service confirms ownership using the same user JWT and returns the vehicle details.

Parking checks EV charging compatibility.

### Step 4 — Calculate price and hold expiry

Parking calculates the booking amount and sets:

```text
hold_expires_at = current_UTC_time + 5 minutes
```

### Step 5 — Lock compatible slots

Parking queries compatible slots ordered by slot number. When the database dialect is PostgreSQL, it adds `FOR UPDATE` to the query.

The row locks prevent two concurrent PostgreSQL booking transactions from selecting the same compatible slot at the same time.

### Step 6 — Prevent overlapping bookings by the same user

Parking checks for an existing active booking belonging to the same user that overlaps the requested interval. If found, the request fails with `USER_BOOKING_OVERLAP`.

This prevents an employee from holding two active bookings for overlapping times, even if the bookings would use different vehicles or slots.

### Step 7 — Find the first free compatible slot

Parking collects the slot IDs already occupied by active overlapping bookings. It then chooses the first compatible slot, in slot-number order, that is not in the occupied set.

If no slot is free, it returns `NO_PARKING_CAPACITY`.

### Step 8 — Create the booking hold

Parking creates a booking with:

- the current user's UUID
- vehicle UUID
- copied vehicle details (snapshots)
- selected slot UUID
- date and time interval
- charging requirement
- status `PAYMENT_PENDING`
- calculated amount
- 5-minute hold expiry

It commits this booking to `parking_db`.

### Step 9 — Create payment in Payment Service

After the booking has been committed, Parking calls Payment Service's internal payment-creation endpoint. It sends booking ID, user ID, amount and expiry.

### Step 10 — Link payment ID

Payment Service returns a `payment_id`. Parking stores that UUID in the booking and commits again.

The API returns a booking response containing the booking ID, vehicle snapshot, slot number, interval, charging request, amount, status, payment ID and hold expiry. If Payment Service is unavailable after the booking commit, Parking's client helper raises a 503; the already-committed pending booking can remain without a `payment_id` until its hold is no longer active and is eventually marked expired by a later booking read/cancel operation.

## 6.7 Booking statuses

The booking status values used in the current Parking implementation are:

| Status | Meaning |
|---|---|
| `PAYMENT_PENDING` | Slot is held temporarily while payment is pending |
| `CONFIRMED` | Payment succeeded while the hold was still valid |
| `EXPIRED` | Payment failed or the payment hold expired |
| `CANCELLED` | Employee cancelled an eligible confirmed booking |

These are stored as strings; there is no database enum type enforcing them.

The Payment Service has its own separate status values: `PENDING`, `SUCCESS` and `FAILED`.

## 6.8 Five-minute hold expiry

`HOLD_DURATION_MINUTES` is set to 5.

A pending booking is considered active only while its hold expiry is in the future. The active-booking filter excludes an expired `PAYMENT_PENDING` booking even if the database status has not yet been updated.

The `_expire_stale_holds()` helper changes the stored status from `PAYMENT_PENDING` to `EXPIRED` when the expiry time has passed. It is called during booking list, booking detail and cancellation operations for the relevant records.

There is no background scheduler or worker in the archive that continuously expires holds. Expiry is therefore enforced in availability/allocation queries through the time-based active filter, and the persisted status is updated lazily when one of the relevant booking endpoints runs.

## 6.9 List and retrieve bookings

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/v1/parking/bookings` | Paginated list of the current user's bookings |
| `GET` | `/api/v1/parking/bookings/{booking_id}` | Retrieve one of the current user's bookings |

The list endpoint supports:

- `page`, default 1, minimum 1
- `page_size`, default 20, between 1 and 100

It sorts by newest booking first and returns `items`, `page`, `page_size` and `total_items`.

Both retrieval endpoints restrict records by `user_id` from the JWT. They also run stale-hold expiration for the records being returned.

## 6.10 Cancellation

**Endpoint:** `POST /api/v1/parking/bookings/{booking_id}/cancel`

Cancellation is allowed only when:

1. The booking belongs to the authenticated user.
2. Its status is `CONFIRMED`.
3. The current local time is earlier than the booking's start datetime.

On success, Parking sets status to `CANCELLED`, records `cancelled_at`, commits, and returns the cancellation response.

A `PAYMENT_PENDING`, `EXPIRED` or already `CANCELLED` booking cannot be cancelled through this endpoint. A confirmed booking cannot be cancelled once its start time has arrived.

The current implementation does not call Payment Service to refund or reverse a payment. No refund workflow is present in the source.

## 6.11 Internal payment callback endpoint

**Endpoint:** `POST /internal/v1/bookings/{booking_id}/payment-result`

This is not an employee-facing endpoint. It is called by Payment Service and protected by `X-Internal-Service-Token`.

The payload contains:

- `payment_id`
- `status` (`SUCCESS` or `FAILED`)
- optional `transaction_id`
- `processed_at`

The callback handler:

1. Validates the internal service token.
2. Loads the booking by ID.
3. Checks that the callback payment ID matches the booking's payment ID when one is already stored.
4. Returns `ALREADY_APPLIED` if the booking is already `CONFIRMED`.
5. Returns `EXPIRED_NO_RESURRECTION` if it is already `EXPIRED`.
6. Rejects a callback against a `CANCELLED` booking.
7. Sets `payment_id` if it was not already set.
8. Checks whether the hold has expired.
9. Sets the booking to `EXPIRED` if the hold has expired or payment status is `FAILED`.
10. Otherwise sets the booking to `CONFIRMED`.
11. Commits and returns the updated booking status.

This means a successful payment callback arriving after the 5-minute hold has expired does not confirm the booking. The booking is marked `EXPIRED` instead.

The callback payload includes transaction ID and processing time, but the current handler does not persist those values in the Booking model. It uses the callback status and payment reference to update booking state.

# 7. Payment Service

## 7.1 Responsibility

Payment Service owns payment records and simulates payment processing. It does not integrate with an actual bank, UPI provider, card processor, wallet provider or payment gateway.

Parking Service creates the pending payment through an internal endpoint. The employee later calls the user-facing payment-processing endpoint. Payment Service updates its own record and sends a callback to Parking Service.

## 7.2 Payment model and methods

Each payment contains:

- Payment UUID
- Booking UUID (unique)
- User UUID
- Amount
- Payment method
- Payment status
- Optional transaction ID
- Expiry timestamp
- Creation timestamp

Allowed payment methods are:

- `UPI`
- `CARD`
- `WALLET`

These represent the selected method for the simulated flow. They do not trigger a real financial transaction.

## 7.3 Create payment — internal endpoint

**Endpoint:** `POST /internal/v1/payments`

This endpoint is protected by the internal service token and is intended for Parking Service.

The request contains booking ID, user ID, positive amount and expiry timestamp.

The implementation checks whether a payment already exists for the booking ID:

- If one exists with the same user ID and amount, it returns the existing payment with HTTP 200.
- If one exists with different user or amount values, it returns a conflict (`PAYMENT_REQUEST_CONFLICT`).
- If none exists, it creates a payment with status `PENDING`, stores it and returns HTTP 201.

The unique constraint on `Payment.booking_id` supports the one-payment-record-per-booking rule. The existing-record check makes the creation endpoint idempotent for matching values.

## 7.4 Process payment — employee endpoint

**Endpoint:** `POST /api/v1/payments/{payment_id}/process`

Request body:

```json
{
  "payment_method": "UPI"
}
```

Flow:

1. Validate the user's JWT and extract the user UUID.
2. Retrieve the payment by both `payment_id` and `user_id`.
3. Return `PAYMENT_NOT_FOUND` if it does not belong to that user or does not exist.
4. Reject payment if its status is not `PENDING`.
5. Reject payment if its expiry timestamp has passed.
6. Determine the simulated result.
7. Store the payment method and final status.
8. Generate a transaction ID for success; failure has no transaction ID.
9. Commit the payment record.
10. Call Parking Service with the payment result.
11. Return the payment processing response.

### Simulated result selection

Configuration defaults:

- `PAYMENT_SIMULATION_DEFAULT_OUTCOME=SUCCESS`
- `ENABLE_TEST_PAYMENT_OVERRIDE=true`
- `ENVIRONMENT=development`

The optional `X-Test-Payment-Outcome` header can request `SUCCESS` or `FAILED` only when the override is enabled and the environment is not production. Otherwise, the configured default outcome is used.

If the configured default is exactly `FAILED`, the result is failed; otherwise the default result is success.

On success, a transaction reference is generated in the form `TXN` followed by ten uppercase hexadecimal characters derived from a UUID.

## 7.5 Payment result retrieval

**Endpoint:** `GET /api/v1/payments/{payment_id}`

The service finds the payment by both payment ID and authenticated user ID. It returns payment ID, booking ID, amount, payment method, status, transaction ID, expiry and creation time.

## 7.6 Payment callback behavior and reliability boundary

After storing the payment result, Payment Service calls `ParkingCallbackClient.deliver_payment_result()`.

The callback helper returns `True` if Parking responds with HTTP 200 and `False` for HTTP errors or non-200 responses. The current `process_payment()` endpoint calls this helper but does not inspect the returned Boolean value. It still returns the payment result to the client.

Therefore, the payment record can be `SUCCESS` while the corresponding booking has not yet been updated if the Parking callback fails. The current source does not show a retry queue, outbox table, scheduled retry worker or reconciliation process for failed callbacks.

# 8. Complete business journeys

## 8.1 Employee login

```text
Client
  -> POST /api/v1/auth/company/send-code
  -> User/Auth validates company email
  -> OTP generated and sent through configured sender
  -> Client receives/supplies OTP
  -> POST /api/v1/auth/company/verify
  -> OTP validated and consumed
  -> User record found or created
  -> JWT issued
  -> Client stores/uses Bearer token
```

## 8.2 Vehicle registration

```text
Client + Bearer JWT
  -> POST /api/v1/vehicles
  -> Vehicle Service validates JWT
  -> user_id extracted from JWT
  -> Vehicle number normalized and validated
  -> Duplicate active vehicle check for that user
  -> Vehicle record inserted into vehicle_db
  -> Vehicle response returned
```

## 8.3 Availability check

```text
Client + Bearer JWT
  -> GET /api/v1/parking/availability
  -> Parking validates date/time rules
  -> Parking calls Vehicle Service with same Bearer JWT
  -> Vehicle Service verifies ownership and active status
  -> Parking checks EV charging compatibility
  -> Parking queries compatible slots
  -> Parking queries overlapping active bookings
  -> Available count and hourly rate returned
```

## 8.4 Booking and payment

```text
Client
  -> POST /api/v1/parking/bookings
       |
       v
Parking validates booking date/time
       |
       v
Parking -> Vehicle Service: validate vehicle ownership
       |
       v
Parking validates EV/charging rules and calculates amount
       |
       v
Parking locks compatible slots (PostgreSQL FOR UPDATE)
       |
       v
Parking checks user overlap and slot occupancy
       |
       v
Parking creates PAYMENT_PENDING booking with 5-minute hold
       |
       v
Parking -> Payment Service: create internal PENDING payment
       |
       v
Payment Service returns payment_id
       |
       v
Parking stores payment_id in booking and returns booking response
       |
       v
Client -> Payment Service: POST /api/v1/payments/{payment_id}/process
       |
       v
Payment Service stores SUCCESS or FAILED
       |
       v
Payment Service -> Parking Service: internal payment-result callback
       |
       v
Parking checks payment reference and hold expiry
       |
       +---- success before expiry ---> CONFIRMED
       |
       +---- failed or hold expired -> EXPIRED
```

# 9. Concurrency and booking protection

The most important concurrency protection in the booking path is PostgreSQL row locking.

The Parking Service:

1. Selects compatible slot rows in slot-number order.
2. Adds `FOR UPDATE` when connected to PostgreSQL.
3. Checks existing active bookings for those slot IDs and the requested interval.
4. Selects a free slot.
5. Inserts the booking and commits.

The row locks are held during the database transaction and released at commit or rollback. The newly committed `PAYMENT_PENDING` booking then participates in later overlap checks while its hold remains valid.

The active booking filter is important after the lock is released: subsequent booking transactions can see the committed pending hold and avoid allocating the same slot for an overlapping interval.

The lock is database transaction protection; it is not the 5-minute hold. The 5-minute hold is business-level payment time. These solve different problems:

- `FOR UPDATE`: prevents concurrent transactions from racing during slot selection.
- `hold_expires_at`: determines how long the pending booking reserves capacity while waiting for payment.

The code adds `FOR UPDATE` only for PostgreSQL. Other database dialects do not receive this lock through that conditional branch.

# 10. Error handling and API responses

Each service has a local `AppError` class and registers FastAPI exception handlers.

The common response shape is:

```json
{
  "error": {
    "code": "SOME_ERROR_CODE",
    "message": "Human-readable explanation.",
    "request_id": "uuid"
  }
}
```

Handled error categories include:

- `AppError`: application-defined status, code and message.
- `RequestValidationError`: HTTP 422 with a service-specific validation code.
- `HTTPException`: returned through a common `HTTP_ERROR` response.
- Other unhandled exceptions: HTTP 500 with `INTERNAL_ERROR` and a generic message.

The error helper reads `request.state.request_id` if present; otherwise it generates a UUID for the error response. The source does not show middleware that establishes a request ID for every request or propagates the same ID across service calls. The `request_id` arguments accepted by the service-client helpers are not currently included in the outgoing requests.

# 11. Configuration and dependencies

Each service uses Pydantic Settings with `.env` loading. Each service folder has an `.env.example` file.

Important settings include:

| Setting | Purpose |
|---|---|
| `SERVICE_NAME` | Service identifier in logs/health response |
| `HOST`, `PORT` | Service host/port configuration values |
| `DATABASE_URL` | Service-specific PostgreSQL URL |
| `JWT_SECRET_KEY` | Shared JWT signing/verification secret |
| `JWT_ALGORITHM` | JWT algorithm, HS256 by default |
| `COMPANY_EMAIL_DOMAIN` | Allowed corporate domain in User/Auth |
| `OTP_EXPIRE_MINUTES` | OTP expiry duration |
| `EMAIL_SENDER_MODE` | Email delivery implementation selector |
| `BUSINESS_TIMEZONE` | Parking business timezone |
| `VEHICLE_SERVICE_URL` | Parking's Vehicle Service base URL |
| `PAYMENT_SERVICE_URL` | Parking's Payment Service base URL |
| `PARKING_SERVICE_URL` | Payment's Parking callback base URL |
| `INTERNAL_SERVICE_TOKEN` | Shared internal-call credential |
| `PAYMENT_SIMULATION_DEFAULT_OUTCOME` | Default simulated payment result |
| `ENABLE_TEST_PAYMENT_OVERRIDE` | Allows the non-production test outcome header |
| `ENVIRONMENT` | Environment label used in sender/payment safeguards |

Main dependencies in the root requirements file are:

- FastAPI
- Uvicorn
- SQLAlchemy
- psycopg
- Alembic
- Pydantic
- pydantic-settings
- email-validator
- HTTPX
- PyJWT
- pytest (not covered further in this reference)

Service-specific requirements are kept in each service folder. Alembic is listed in Parking Service's requirements because the archive contains a Parking migration setup.

# 12. Startup, database initialization and local execution

## 12.1 Initialize PostgreSQL

Create the four roles and databases using:

```bash
psql -U postgres -f scripts/init_postgres.sql
```

Then ensure each service has its own `.env` with the matching database URL and shared security settings. The `.env.example` files show the expected variable names and local defaults.

## 12.2 Start on Windows

The PowerShell script is:

```powershell
.\scripts\start_all.ps1
```

It expects the root `.venv\Scripts\python.exe` to exist. It opens a separate PowerShell window for each service and runs Uvicorn on its assigned port. By default it enables `--reload`.

For a run without auto-reload:

```powershell
.\scripts\start_all.ps1 -NoReload
```

The script prints the Swagger URLs:

- User/Auth: `http://127.0.0.1:8001/docs`
- Vehicle: `http://127.0.0.1:8002/docs`
- Parking: `http://127.0.0.1:8003/docs`
- Payment: `http://127.0.0.1:8004/docs`

## 12.3 Start with Bash

The Bash script uses the root virtual environment's Uvicorn executable and starts all four processes in the background:

```bash
./scripts/start_all.sh
```

It starts the same four ports and waits while the processes are running.

## 12.4 Stop on Windows

```powershell
.\scripts\stop_all.ps1
```

The script attempts to close the PowerShell service windows and also checks ports 8001–8004 for remaining listeners.

## 12.5 Health checks

Each service exposes `GET /health`, returning a simple object with `status: ok` and the configured service name. These endpoints are used to verify that each service is reachable.

# 13. Migrations and schema creation

The service startup code imports model metadata and calls `Base.metadata.create_all(bind=engine)` when the application starts, unless a database dependency override is present (as occurs in certain test setups).

Parking Service additionally contains an Alembic setup and one initial migration:

- `services/parking-service/alembic.ini`
- `services/parking-service/alembic/env.py`
- `services/parking-service/alembic/versions/0001_create_parking_tables.py`

The initial migration creates `parking_slots` and `bookings`.

Therefore, the archive contains both startup-time `create_all` behavior and an Alembic migration for Parking. The presence of the migration does not mean all services currently use an Alembic migration history; the other services rely on startup metadata table creation in the supplied code.

# 14. Operational and performance utility scripts

The repository includes utility scripts beyond the four services:

### `scripts/load_check.py`

A simple HTTP load and response-time benchmark. It measures:

1. Parking health endpoint (baseline route with no database access).
2. Authenticated bookings read (JWT validation plus PostgreSQL read path).
3. Availability check (Parking-to-Vehicle HTTP request plus Parking database query).

It accepts `--requests` and `--concurrency`; defaults are 200 requests and 50 concurrent workers. It reports status counts, total wall time, throughput and latency statistics including minimum, average, p50, p95 and maximum.

### `scripts/booking_load_check.py`

A concurrent write-path benchmark for booking creation. Its documented path is Vehicle validation → PostgreSQL `FOR UPDATE` slot lock in Parking → Payment creation. It creates temporary users/vehicles, fires concurrent booking requests behind a thread barrier, checks that successful allocations do not duplicate a slot, reports status counts and latency, and cleans up generated test data.

Default concurrency stages are 20, 50 and 100 distinct users. This script directly targets the slot-allocation and write-path concurrency behavior.

# 15. Current implementation boundaries and gaps

This section is deliberately explicit because it is easy to accidentally describe a planned feature as though it already exists.

## 15.1 Authentication: email OTP versus corporate SSO

The supplied source implements corporate email OTP with a local console sender. It does not implement corporate OAuth/OIDC/SSO, does not redirect to an identity provider, and does not validate an identity-provider-issued token.

This conflicts with the later project direction discussed in our conversations: company-provided OAuth/OIDC (corporate SSO) was selected as the sole authentication method. That later decision is not reflected in this ZIP. If SSO remains the final decision, the current OTP routes, console sender and OTP database flow need to be replaced with the corporate identity-provider flow. The project reference above documents the code that is present now.

## 15.2 Vehicle entity and `vehicle_id`

The supplied source contains:

- A separate Vehicle Service.
- A `Vehicle` SQLAlchemy model.
- A `vehicles` table in `vehicle_db`.
- Vehicle CRUD endpoints.
- A `vehicle_id` in the booking request and Booking table.
- A Parking-to-Vehicle API call during availability and booking creation.

Therefore, this archive does use a separate vehicle record and vehicle ID. This conflicts with the later design direction discussed in our conversations to avoid a separate Vehicle entity/vehicle ID and to keep vehicle details inline with the booking. That later change is not reflected in this ZIP. Decide which design is authoritative before describing the final implementation.

## 15.3 Same-hour grace rule is not present

The earlier discussed rule allowing the current-hour block when the request occurs within the first 30 minutes is not implemented in `validate_booking_interval()`.

The current code creates a datetime from the requested date and start time and rejects it whenever `start_datetime <= now_local`. Because start times must also be whole-hour boundaries, a request at 09:20 for a 09:00 start is rejected. The next valid start would need to be a future whole-hour boundary.

## 15.4 Five-minute minimum lead time is not enforced

The code enforces a 5-minute payment hold after booking creation. It does not enforce a separate minimum of 5 minutes between the current time and the requested booking start. It only checks that the start is strictly in the future.

## 15.5 EV parking compatibility is narrower than “EV can park anywhere”

The current slot query requires `is_charging_enabled` to exactly equal `requires_charging`. Consequently, when `requires_charging=False`, it selects normal slots and excludes charging-enabled slots. An EV booking that does not request charging therefore uses the normal slot pool in this implementation; it cannot use a charging-enabled slot through this query.

If the business requirement is that any EV may use either normal or charging-enabled parking when it does not need charging, the slot-selection query needs different logic.

## 15.6 Slot status is computed, not stored

The current `ParkingSlot` model has no `AVAILABLE`, `RESERVED`, `OCCUPIED` or `UNAVAILABLE` status column. Availability is calculated from the date/time overlap of active bookings. Any design diagram or presentation that describes persistent slot-status values would go beyond this source.

## 15.7 No real payment integration

Payment is simulated. The selected payment method is stored, the result is chosen through configuration or the optional development header, and a synthetic transaction reference is generated for success. No bank, card, UPI, wallet or payment-gateway API is called.

## 15.8 Callback retry and reconciliation are absent

Payment Service commits the payment result before attempting the Parking callback. It ignores the Boolean callback-delivery result and still returns the payment result to the client. The current source does not show durable callback retries, an outbox, a queue or a reconciliation worker.

## 15.9 Refund flow is absent

Parking can cancel a confirmed booking before its start time, but the cancellation handler does not ask Payment Service for a refund or reverse a successful payment. No refund state or refund API is present.

## 15.10 No automatic occupancy/completion transition

The source has booking statuses `PAYMENT_PENDING`, `CONFIRMED`, `EXPIRED` and `CANCELLED`. It does not define or automatically transition a booking to `OCCUPIED`, `COMPLETED` or another post-start status. There is no background scheduler for these transitions.

## 15.11 OTP hardening and email delivery remain incomplete

The current OTP implementation stores the raw code in a database column named `code_hash`, does not use the `attempt_count` field for lockout, and has no rate-limiting implementation in the shown route. The only configured email sender is the console development sender.

## 15.12 Development credentials are placeholders

The archive uses predictable example secrets and passwords in code defaults and `.env.example`. Those values are suitable only as local development placeholders. They must not be used as production secrets.

## 15.13 No gateway or reverse proxy is included

The services are directly exposed on ports 8001–8004 in the local startup scripts. No Nginx configuration, API Gateway service, TLS termination setup or routing configuration is present in the archive.

## 15.14 No container or cloud deployment files are included

The supplied archive contains no Dockerfiles, Docker Compose file, Kubernetes manifests, Jenkinsfile, Terraform configuration or AWS deployment configuration. The code includes local startup scripts and PostgreSQL initialization, but those are not a complete containerized CI/CD/cloud deployment.

## 15.15 No frontend source is included

The architecture diagram refers to a client/web frontend, but the supplied source archive contains the four backend services and scripts, not a browser frontend application.

# 16. Source folder map

```text
v3Simplified-main/
│
├── requirements.txt
│
├── scripts/
│   ├── init_postgres.sql
│   ├── start_all.ps1
│   ├── start_all.sh
│   ├── stop_all.ps1
│   ├── run_all_tests.ps1
│   ├── run_all_tests.sh
│   ├── load_check.py
│   └── booking_load_check.py
│
├── services/
│   ├── user-auth-service/
│   │   └── app/
│   │       ├── api/v1/auth.py
│   │       ├── core/config.py
│   │       ├── core/database.py
│   │       ├── core/security.py
│   │       ├── core/errors.py
│   │       ├── models/auth.py
│   │       ├── schemas/auth.py
│   │       ├── services/email_sender.py
│   │       └── main.py
│   │
│   ├── vehicle-service/
│   │   └── app/
│   │       ├── api/v1/vehicles.py
│   │       ├── core/config.py
│   │       ├── core/database.py
│   │       ├── core/security.py
│   │       ├── core/errors.py
│   │       ├── models/vehicle.py
│   │       ├── schemas/vehicle.py
│   │       └── main.py
│   │
│   ├── parking-service/
│   │   ├── alembic/
│   │   └── app/
│   │       ├── api/v1/parking.py
│   │       ├── api/internal.py
│   │       ├── core/config.py
│   │       ├── core/database.py
│   │       ├── core/security.py
│   │       ├── core/errors.py
│   │       ├── core/clock.py
│   │       ├── models/parking.py
│   │       ├── schemas/parking.py
│   │       ├── services/rules.py
│   │       ├── services/clients.py
│   │       └── main.py
│   │
│   └── payment-service/
│       └── app/
│           ├── api/v1/payments.py
│           ├── core/config.py
│           ├── core/database.py
│           ├── core/security.py
│           ├── core/errors.py
│           ├── models/payment.py
│           ├── schemas/payment.py
│           ├── services/parking_callback.py
│           └── main.py
│
└── tests/  (present, intentionally not covered in this log)
```

# 17. Main API inventory

## User/Auth Service — port 8001

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | Health status |
| POST | `/api/v1/auth/company/send-code` | Public | Send OTP |
| POST | `/api/v1/auth/company/verify` | Public | Verify OTP and issue JWT |
| GET | `/api/v1/users/me` | Bearer JWT | Read profile |
| PATCH | `/api/v1/users/me` | Bearer JWT | Update profile name |

## Vehicle Service — port 8002

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | Health status |
| POST | `/api/v1/vehicles` | Bearer JWT | Register vehicle |
| GET | `/api/v1/vehicles` | Bearer JWT | List own active vehicles |
| GET | `/api/v1/vehicles/{vehicle_id}` | Bearer JWT | Get one owned vehicle |
| PUT | `/api/v1/vehicles/{vehicle_id}` | Bearer JWT | Update vehicle |
| DELETE | `/api/v1/vehicles/{vehicle_id}` | Bearer JWT | Deactivate vehicle |

## Parking Service — port 8003

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | Health status |
| GET | `/api/v1/parking/availability` | Bearer JWT | Check compatible slot availability |
| POST | `/api/v1/parking/bookings` | Bearer JWT | Create booking and payment hold |
| GET | `/api/v1/parking/bookings` | Bearer JWT | List own bookings |
| GET | `/api/v1/parking/bookings/{booking_id}` | Bearer JWT | Get own booking |
| POST | `/api/v1/parking/bookings/{booking_id}/cancel` | Bearer JWT | Cancel eligible booking |
| POST | `/internal/v1/bookings/{booking_id}/payment-result` | Internal token | Apply Payment callback |

## Payment Service — port 8004

| Method | Path | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | Health status |
| POST | `/internal/v1/payments` | Internal token | Create pending payment |
| POST | `/api/v1/payments/{payment_id}/process` | Bearer JWT | Simulate payment processing |
| GET | `/api/v1/payments/{payment_id}` | Bearer JWT | Retrieve own payment |

---

# 18. Core facts to retain when discussing the project

1. It is a four-service FastAPI backend with ports 8001–8004.
2. Each service owns a separate PostgreSQL database and connects through its own SQLAlchemy configuration.
3. User/Auth issues JWTs; the other services validate those JWTs.
4. Parking forwards the employee JWT to Vehicle Service to validate vehicle ownership.
5. Parking creates a booking in `PAYMENT_PENDING`, with a five-minute payment hold.
6. Parking creates the pending payment in Payment Service using an internal service token.
7. Payment processing is simulated, not a real gateway integration.
8. Payment Service calls Parking back using an internal service token.
9. Parking confirms only if payment succeeds before the hold expires; failure or late success results in an `EXPIRED` booking.
10. Slot allocation is automatic and uses PostgreSQL `FOR UPDATE` in the booking transaction.
11. Current source allocates 100 seeded slots: 60 car and 40 bike, of which 15 are charging-enabled.
12. Current rules are Monday–Saturday, 07:00–22:00, today/tomorrow only, whole-hour intervals, maximum 12 hours, ₹10/hour standard and ₹20/hour charging.
13. Cancellation is limited to confirmed bookings before their start time. No refund is implemented.
14. Current source uses email OTP, not corporate SSO; and it contains a Vehicle model/service and booking `vehicle_id`.
15. The repository currently provides local-run scripts and load-check utilities, but no frontend, gateway, Docker/Kubernetes/Jenkins/AWS deployment configuration.

**End of project reference log.**
