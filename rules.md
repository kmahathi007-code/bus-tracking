# Architectural, Security & Engineering Rules — City Bus Route Tracking & Alert System

> **Document Purpose:** This file defines the mandatory engineering standards, AWS security rules, DynamoDB/SNS conventions, error-handling policies, UI/UX guidelines, and quality gates for the **Pan-India City Bus Route Tracking and Alert System**. Every file written in this repository must adhere to these rules.

---

## 1. Core Architectural Principles

1. **Cloud-Native & Stateless Compute**
   - The Flask application (`app.py`) must remain **stateless** across HTTP requests so multiple instances can run horizontally behind an **AWS Application Load Balancer (ALB)** in an **EC2 Auto Scaling Group (ASG)**.
   - Never rely on local disk files as the primary production database. All persistent application data belongs in **AWS DynamoDB**.
   - Local in-memory storage is permitted **strictly as an automatic development/demo fallback** when AWS credentials or DynamoDB tables are unreachable, and must clearly indicate fallback mode in the UI/logs.
   - Use Gunicorn as the WSGI server behind Nginx in production (never Flask's built-in development server in EC2 production).
   - Provide a lightweight `GET /health` endpoint returning JSON (`{"status": "ok", ...}`) with HTTP `200` for ALB target group health checks.

2. **Pan-India Geographic Scope**
   - Route data, stop sequences, search filters, and sample live buses must cover **cities across all 28 States and 8 Union Territories of India** (metro, Tier-1, Tier-2, and regional transit hubs).
   - Every route must include accurate `city`, `state`, `operator` (e.g., DTC, BEST, BMTC, MTC, WBTC, TSRTC, PMPML, AMTS, JCTSL, KSRTC, UPSRTC, etc.), realistic Indian stop names, valid latitude/longitude coordinates within India's bounding box (`6.0° N` to `37.5° N`, `68.0° E` to `97.5° E`), and fares denominated in **INR (`₹`)**.
   - Search must gracefully support case-insensitive partial matching by **Route Number**, **Source Stop**, **Destination Stop**, **Any Intermediate Stop**, **City**, or **State/UT**.

3. **Strict Separation of Responsibilities**
   - `app.py`: Flask routes, session authentication, RBAC guards, DynamoDB CRUD + fallback repository layer, SNS publishing helper, REST JSON APIs for live auto-refresh, and `/health`.
   - `aws_setup.py`: Idempotent Boto3 provisioning script to create DynamoDB tables (with GSI), create the SNS topic, and seed Pan-India routes/buses/demo accounts. Safe to re-run without duplicating data or crashing on existing resources.
   - `bus_simulator.py`: Background simulator that advances active buses along their stop sequences, interpolates GPS coordinates, recalculates ETAs, occasionally simulates realistic delays/occupancy shifts, and triggers SNS proximity/delay alerts.
   - `templates/`: Jinja2 views inheriting cleanly from `base.html`.
   - `static/css/style.css`: Single cohesive transit-grade responsive stylesheet using CSS custom properties (no bloated external frameworks required).

---

## 2. AWS Security & IAM Rules

1. **Zero Hardcoded Credentials**
   - **NEVER** hardcode `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, passwords, or Flask `SECRET_KEY` values in source code or commit them to Git.
   - On EC2, rely exclusively on the **default Boto3 credential chain** via the attached IAM Instance Profile (**`CityBusEC2Role`**).
   - Locally, developers configure credentials via environment variables (`AWS_REGION`, `AWS_PROFILE`) or `~/.aws/credentials`.
   - Read `SECRET_KEY` from the `FLASK_SECRET_KEY` environment variable (in production sourced from AWS Systems Manager Parameter Store or Secrets Manager). Generate a temporary random fallback key only when running locally in non-production mode (logging a warning).

2. **Least-Privilege IAM Policy (`CityBusEC2Role`)**
   - Grant permissions **only** to the exact four DynamoDB tables, the `route_id` GSI, and the single SNS topic:
     - **DynamoDB Tables:** `BusUsers`, `BusRoutes`, `LiveBuses`, `LiveBuses/index/route_id-index`, `BusAlerts`
     - **Allowed DynamoDB Actions:** `GetItem`, `PutItem`, `UpdateItem`, `DeleteItem`, `Query`, `Scan`, `BatchWriteItem`, `DescribeTable` (setup script only uses `CreateTable` via deployment/admin credentials, not `CityBusEC2Role`).
     - **SNS Topic:** `arn:aws:sns:<region>:<account-id>:CityBusRouteAlerts`
     - **Allowed SNS Actions:** `Publish`, `Subscribe`, `ListSubscriptionsByTopic`
   - Do **not** attach `AdministratorAccess`, `AmazonDynamoDBFullAccess`, or `AmazonSNSFullAccess` in production.

3. **Application Authentication & Input Security**
   - Hash all passwords using `werkzeug.security.generate_password_hash` and verify with `check_password_hash`. Never store plaintext passwords in `BusUsers`.
   - Enforce Role-Based Access Control (RBAC):
     - **Public / Guest:** Landing page (`/` with Sign In / Sign Up prominently displayed), route search preview, `/login`, `/register`, `/health`.
     - **Authenticated Commuter:** Full route tracking, live map/timeline updates, alert subscriptions, personal alerts feed.
     - **Admin / Operator:** `/admin` route management (create/edit/delete routes), live bus status overrides, manual alert broadcasts, and simulator trigger endpoints.
   - Set secure session cookie attributes: `SESSION_COOKIE_HTTPONLY = True`, `SESSION_COOKIE_SAMESITE = 'Lax'`, and `SESSION_COOKIE_SECURE = True` when running behind HTTPS/ALB (`PREFERRED_URL_SCHEME=https` via `ENABLE_SECURE_COOKIES=true`).
   - Protect against XSS using Jinja2 auto-escaping (never use `|safe` on user-supplied text).
   - Validate and sanitize all form and JSON inputs server-side (types, lengths, coordinate bounds, valid status enums: `On-Time`, `Delayed`, `Full`).
   - Support CSRF protection tokens on state-changing POST forms (lightweight session-bound token validator).

---

## 3. DynamoDB & SNS Data Conventions

1. **Table Schemas**
   - `BusUsers` — PK: `user_id` (String, UUID or normalized ID). Fields: `email` (lowercase), `phone` (E.164 format e.g. `+91XXXXXXXXXX`), `full_name`, `password_hash`, `role` (`commuter` | `admin`), `home_city`, `home_state`, `subscribed_routes` (List of `route_id`), `stop_subscriptions` (List of maps `{route_id, stop_name, threshold_stops}`), `created_at`.
   - `BusRoutes` — PK: `route_id` (String, e.g., `IN-DL-102`). Fields: `route_number`, `route_name`, `city`, `state`, `operator`, `source_stop`, `destination_stop`, `stops` (ordered List of maps `{name, lat, lng, offset_mins}`), `schedule_start`, `schedule_end`, `frequency_mins`, `fare_inr`, `distance_km`, `is_active`.
   - `LiveBuses` — PK: `bus_id` (String). **GSI:** `route_id-index` (PK: `route_id`). Fields: `route_id`, `route_number`, `city`, `state`, `vehicle_no`, `lat`, `lng`, `current_stop_index`, `current_stop`, `next_stop`, `eta_mins`, `delay_mins`, `status` (`On-Time` | `Delayed` | `Full`), `direction` (`outbound` | `inbound`), `occupancy_pct`, `last_updated` (ISO-8601 UTC).
   - `BusAlerts` — PK: `alert_id` (String, UUID). Fields: `route_id`, `route_number`, `bus_id`, `city`, `state`, `alert_type` (`proximity` | `delay` | `broadcast` | `subscription`), `severity` (`info` | `warning` | `critical`), `title`, `message`, `target_stop`, `sns_status` (`sent` | `simulated` | `failed`), `sns_message_id`, `created_at` (ISO-8601 UTC).

2. **Billing & Type Safety**
   - Use **`PAY_PER_REQUEST` (On-Demand)** billing mode for DynamoDB tables so the system scales seamlessly during peak commute hours without manual RCU/WCU capacity tuning.
   - Always convert Python `float` values to `decimal.Decimal(str(val))` before writing to DynamoDB, and recursively convert `Decimal` back to `float` / `int` before JSON serialization or Jinja rendering.
   - Store all timestamps in ISO-8601 UTC format (`datetime.now(timezone.utc).isoformat()`).

3. **SNS Notification Hygiene**
   - Topic name: **`CityBusRouteAlerts`**.
   - Alert messages must be concise, actionable, and include route number, city, bus ID, and ETA/delay (e.g., `"Bus DL-102 is 2 stops away from Rajiv Chowk (ETA: 6 mins)"`).
   - Enforce cooldown/deduplication logic in `bus_simulator.py` so the same bus does not spam duplicate proximity or delay alerts on consecutive ticks.

---

## 4. Error Handling & Graceful Fallback Rules

1. **Mandatory `try/except` Around Every AWS Call**
   - Wrap every Boto3 call (DynamoDB and SNS) in explicit `try/except` handling `(NoCredentialsError, PartialCredentialsError, ClientError, BotoCoreError, EndpointConnectionError, Exception)`.
   - Never leak stack traces, ARNs, IAM errors, or internal secrets to end users. Log detailed diagnostics server-side via Python `logging` and return clear, user-friendly flash/banner messages.

2. **Automatic Fallback Mode**
   - At startup (and on AWS connectivity failure), detect whether AWS DynamoDB/SNS are reachable.
   - If AWS is not yet configured locally, transparently switch to the **Local In-Memory Data Store** seeded with the same Pan-India dataset so every feature (Sign Up, Sign In, Search, Live Tracking, Alert Subscription, Admin CRUD, Simulator updates) works smoothly with zero crashes.
   - Display a subtle, informative status badge (e.g., `Cloud Mode: AWS DynamoDB` vs. `Local Demo Mode — AWS credentials not configured`) in the navigation bar or footer and in the admin dashboard.
   - Provide a clean message whenever an SNS publish is skipped or simulated locally.

3. **Consistent HTTP Error Responses**
   - Implement custom error handling for `404` and `500` responses so users never see raw Werkzeug error pages.
   - JSON API endpoints (`/api/*`) must always return well-formed JSON with appropriate HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `500`).

---

## 5. Python & Frontend Coding Standards

1. **Python Standards**
   - Follow PEP 8, clear function docstrings, type hints where helpful, and modular helper functions.
   - Load environment variables cleanly (`os.getenv`) with safe defaults for local development (`AWS_REGION` default: `ap-south-1` — Mumbai).
   - Never block request threads with infinite loops or heavy background sleeps inside `app.py`.

2. **UI / UX & Front Page Rules**
   - **Front Page (`index.html`) MUST clearly display Sign In and Sign Up** options (both in the top navigation bar and prominently in the hero section / authentication CTA card for guests) so new and returning commuters can immediately authenticate.
   - Clean, modern **transit-style aesthetic**: deep slate/navy header, crisp white/light surface cards, clear status badges:
     - `On-Time`: emerald green
     - `Delayed`: amber/orange
     - `Full`: crimson red
   - Visual **route stop timeline** (`route_tracker.html`) highlighting completed stops, current bus position, upcoming stops, and live ETAs.
   - Pan-India **search card** with State/UT dropdown, City selector/search, Route Number, Source Stop, and Destination Stop inputs.
   - Responsive layout supporting desktop, tablet, and mobile viewports (no horizontal overflow, legible touch targets).
   - Lightweight vanilla JavaScript for periodic auto-refresh (`setInterval` polling `/api/routes/<route_id>/live` and `/api/alerts`), pause/resume toggle, last-updated timestamp, and client-side search filter helpers.

---

## 6. Testing & Verification Rules (Zero-Issue Gate)

Before declaring the build complete, every item below must pass:
1. `python -m py_compile` passes with zero syntax errors for `app.py`, `aws_setup.py`, and `bus_simulator.py`.
2. Automated smoke tests (Flask test client) verify HTTP `200` / expected redirects for:
   - `/` (confirm Sign In & Sign Up links/buttons are rendered)
   - `/login`, `/register`, `/logout`
   - `/routes/<route_id>` (route tracker timeline)
   - `/alerts` (authenticated commuter alert preferences & history)
   - `/admin` (access denied for non-admin, accessible for admin)
   - `/health` (returns HTTP `200` JSON)
   - `/api/routes`, `/api/routes/<route_id>/live`, `/api/buses/update`, `/api/alerts`
3. End-to-end flow check: Register a new user → Sign in → Search an Indian route by state/city/stop → View live tracking → Subscribe to proximity/delay alerts → Sign in as Admin → Update bus status / broadcast alert → Run simulator single-tick (`--once`) → Confirm live position, ETA, and alert log update correctly.
4. No broken links, missing template variables, Jinja errors, missing static assets, or JavaScript console errors.
