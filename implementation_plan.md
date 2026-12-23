# Implementation Plan — Pan-India City Bus Route Tracking & Alert System

> **Stack:** Python 3 · Flask · Boto3 · AWS DynamoDB · AWS SNS · Gunicorn/Nginx on AWS EC2 (ALB + Auto Scaling Ready)
> **Default AWS Region:** `ap-south-1` (Asia Pacific — Mumbai)
> **Target Folder:** `d:\bus tracking`

---

## Target Folder Structure

```text
d:\bus tracking\
├── rules.md                  # Mandatory architecture, IAM, error-handling & UI rules
├── implementation_plan.md    # This phased execution plan
├── requirements.txt          # Python dependencies (Flask, boto3, gunicorn, python-dotenv)
├── aws_setup.py              # Idempotent DynamoDB + SNS provisioning & Pan-India seed data
├── app.py                    # Stateless Flask app, auth/RBAC, DynamoDB/fallback layer, SNS, APIs
├── bus_simulator.py          # Real-time GPS movement, ETA updater & alert trigger simulator
├── templates/
│   ├── base.html             # Shared navbar, cloud-mode indicator, flash alerts, footer
│   ├── index.html            # Landing page with prominent Sign In / Sign Up & Pan-India search
│   ├── route_tracker.html    # Live route timeline, bus status cards & auto-refreshing ETAs
│   ├── alerts.html           # Commuter proximity/delay alert subscriptions & history feed
│   ├── admin.html            # Admin/Operator dashboard (routes CRUD, live status, broadcasts)
│   ├── login.html            # Commuter & Admin sign-in page
│   └── register.html         # Commuter registration page (Indian city/state, email, phone)
└── static/
    └── css/
        └── style.css         # Responsive transit-style UI design system
```

---

## Phased Build Plan

### Phase 1: Project Standards & Architecture (Current Phase — Completed Once Approved)
- [x] Create `rules.md` enforcing stateless architecture, least-privilege IAM, `try/except` fallbacks, Pan-India data coverage, authentication/RBAC, and zero-issue verification gates.
- [x] Create `implementation_plan.md` detailing exact schemas, API routes, templates, simulator logic, and AWS EC2 deployment workflow.
- [ ] **Confirmation Gate:** Review and approve `rules.md` and `implementation_plan.md` before writing any application code.

---

### Phase 2: Dependencies & AWS Provisioning (`requirements.txt` & `aws_setup.py`)
1. Create `requirements.txt` with pinned-compatible dependencies:
   - `Flask>=3.0,<4.0`
   - `boto3>=1.34`
   - `gunicorn>=21.2`
   - `python-dotenv>=1.0`
   - `Werkzeug>=3.0`
2. Build `aws_setup.py`:
   - Idempotent provisioning using `boto3` in `AWS_REGION` (defaults to `ap-south-1`).
   - Create DynamoDB tables with `PAY_PER_REQUEST` billing mode:
     1. `BusUsers` (PK: `user_id`)
     2. `BusRoutes` (PK: `route_id`)
     3. `LiveBuses` (PK: `bus_id`, GSI: `route_id-index` on `route_id` with `ALL` projection)
     4. `BusAlerts` (PK: `alert_id`)
   - Wait until each table reaches `ACTIVE` status before seeding.
   - Create/fetch SNS topic **`CityBusRouteAlerts`** and print its Topic ARN.
   - Seed comprehensive **All-India City Bus Dataset** covering **all 28 States and 8 Union Territories of India** (36+ cities / transit hubs with authentic state/city operators, real stop names, realistic GPS lat/lng coordinates, schedules, frequencies, and INR fares):
     - **North:** Delhi (DTC), Chandigarh (CTU), Jaipur (JCTSL), Lucknow (LCTSL), Kanpur, Agra, Varanasi, Dehradun, Shimla, Srinagar (JKSRTC), Leh, Amritsar, Ludhiana.
     - **West:** Mumbai (BEST), Pune (PMPML), Nagpur, Nashik, Ahmedabad (AMTS/BRTS), Surat (Sitilink), Vadodara, Panaji (KTCL), Daman.
     - **South:** Bengaluru (BMTC), Mysuru, Chennai (MTC), Coimbatore, Madurai, Hyderabad (TSRTC), Vijayawada (APSRTC), Visakhapatnam, Kochi (KMRL/KSRTC), Thiruvananthapuram, Puducherry (PRTC), Kavaratti, Port Blair.
     - **East & Central:** Kolkata (WBTC), Bhubaneswar (Mo Bus), Patna (BSRTC), Ranchi, Bhopal (BCLL), Indore (AICTSL), Raipur.
     - **North-East:** Guwahati (ASTC), Shillong, Imphal, Agartala, Aizawl, Kohima, Itanagar, Gangtok (SNT).
   - Seed initial active `LiveBuses` across routes (mix of `On-Time`, `Delayed`, and `Full` statuses).
   - Seed initial `BusAlerts` (recent sample arrival/delay alerts).
   - Seed demo accounts with **hashed passwords** (credentials printed cleanly in CLI output for local testing and clearly marked to change in production):
     - Demo Admin (`admin@citybus.in`)
     - Demo Commuter (`commuter@citybus.in`)
   - Wrap all AWS operations in `try/except` with clear status output and zero unhandled crashes if credentials are missing.
   - Support CLI flags: `--seed-only`, `--region <region>`, `--dry-run`.

---

### Phase 3: Flask Backend & Cloud/Fallback Data Layer (`app.py`)
1. **Configuration & Resilience**
   - Load environment variables (`AWS_REGION`, `FLASK_SECRET_KEY`, `SNS_TOPIC_NAME`, `SIMULATOR_API_KEY`, `FORCE_LOCAL_MODE`).
   - Implement a clean **Repository / Service Layer** with automatic failover:
     - Connects to DynamoDB (`BusUsers`, `BusRoutes`, `LiveBuses`, `BusAlerts`) and SNS (`CityBusRouteAlerts`).
     - Handles `Decimal` ↔ `float`/`int` serialization transparently.
     - If AWS credentials, permissions, or network are unavailable, seamlessly falls back to an **in-memory Pan-India data store** initialized with the exact same dataset, setting `cloud_status` metadata for UI banners and logs.
   - Implement helper `publish_alert(...)` that writes to `BusAlerts` and attempts SNS `publish()` inside `try/except`, returning clear delivery metadata (`sent` / `simulated` / `failed`).
2. **Authentication, RBAC & CSRF**
   - Session-based login/logout/register using Werkzeug password hashing.
   - CSRF token helper injected into Jinja templates and validated on state-changing POST forms.
   - Decorators: `@login_required`, `@admin_required`.
3. **Web Page Routes**
   - `GET /` — Landing & Pan-India search page with **prominent Sign In / Sign Up** buttons & CTA banner for guests, plus quick state/city/stop/route search cards and summary metrics.
   - `GET|POST /register` — Commuter sign-up (Name, Email, Phone `+91...`, Home State/UT, Home City, Password). Optionally offers SNS email subscription request.
   - `GET|POST /login` — Sign in for both Commuters and Admins with safe `next` redirect handling.
   - `POST /logout` — Clears session cleanly.
   - `GET /route/<route_id>` — Live route tracker view showing full stop sequence timeline, live buses, current/next stop, ETA, occupancy badge, GPS coordinates, fare (`₹`), schedule, and quick "Subscribe to Route" action.
   - `GET|POST /alerts` — Manage route & proximity stop subscriptions (e.g., notify when bus is `2` stops away) and view live alerts feed filtered by subscribed routes or city/state.
   - `GET|POST /admin` — Admin/Operator portal:
     - Add new route or edit/delete existing routes (with stop list parser).
     - Update live bus status (`On-Time`, `Delayed`, `Full`), current stop, delay mins, and ETA.
     - Broadcast manual delay/service alert to SNS & `BusAlerts`.
     - One-click "Advance Simulation Tick" button for easy live testing.
   - `GET /health` — ALB health check endpoint returning HTTP `200` JSON (`status`, `mode`, `region`, `routes_count`, `timestamp`).
4. **REST JSON APIs (for Live Auto-Refresh & Simulator)**
   - `GET /api/routes` — Search/filter routes (`q`, `state`, `city`, `source`, `destination`).
   - `GET /api/routes/<route_id>/live` — Returns live bus positions, stops, ETAs, and active statuses for auto-refreshing `route_tracker.html`.
   - `GET /api/states-cities` — Returns mapped Indian States/UTs and cities for dynamic dropdown filtering.
   - `GET /api/alerts` — Returns latest alerts (optionally filtered by `route_id` or `city`).
   - `POST /api/buses/update` — Updates a bus's GPS coordinates, current/next stop, ETA, delay, and status (accepts Admin session or `X-Simulator-Key` header), automatically evaluating proximity & delay alert thresholds.
5. **Error Handlers**
   - Custom friendly `404` and `500` responses (HTML for browser requests, JSON for `/api/*`).

---

### Phase 4: Frontend UI & Responsive Transit Design (`templates/` & `static/css/style.css`)
1. **`static/css/style.css`**
   - Modern transit-system design palette (deep navy `#0f2942`, royal transit blue `#1d6fd6`, crisp light background `#f4f7fb`, clean white cards, subtle elevation).
   - High-contrast status badges: `On-Time` (green), `Delayed` (amber), `Full` (red).
   - Vertical/horizontal responsive route stop timeline with animated pulse indicator on active bus stops.
   - Accessible focus states, mobile hamburger/stacked navigation, responsive CSS Grid layouts for all screen sizes.
2. **`templates/base.html`**
   - Top navbar with brand logo, navigation links (Routes, Alerts, Admin for admins), **Sign In / Sign Up** buttons for guests (or user profile + Sign Out when logged in).
   - Subtle system status bar showing `AWS DynamoDB/SNS Connected` or `Local Demo Mode`.
   - Flash message toast/banner area + clean footer with health link.
3. **`templates/index.html`**
   - Hero section featuring a **dedicated Sign In / Sign Up callout** right on the front page so guests immediately see authentication options.
   - **Pan-India Route Search Card:** Filter by State/UT, City, Route Number, Source Stop, or Destination Stop.
   - System KPI strip (States & UTs Covered: `36`, Active Cities, Active Buses, Live Alerts).
   - Clean route result cards showing operator, route number, source → destination, city/state badge, fare (`₹`), live bus count, worst/summary status badge, and "Track Live" button.
   - Featured Regional Hubs section (North, West, South, East/Central, North-East quick links).
4. **`templates/route_tracker.html`**
   - Route summary header (operator, schedule, frequency, distance, fare in `₹`, Subscribe button).
   - Active buses panel with live GPS coordinates, current stop, next stop, ETA countdown, delay indicator, occupancy bar, and status badge.
   - Interactive **Stop Timeline** displaying all stops along the route with live bus markers positioned accurately at each stop.
   - Lightweight inline JavaScript polling `/api/routes/<route_id>/live` every `8 seconds` (with Pause/Resume toggle, manual Refresh button, and Last Updated timestamp).
5. **`templates/alerts.html`**
   - Add Alert Subscription form (select any Pan-India route, optional target stop, proximity threshold `1–5` stops, delay alert toggle).
   - Active Subscriptions list with one-click Unsubscribe.
   - Live Alerts Feed with severity indicators, delivery status (`SNS Sent` / `Simulated`), timestamps, and filter by route/type.
6. **`templates/admin.html`**
   - Overview stats (Total Routes, Live Buses, Delayed Buses, Alerts Sent).
   - **Add / Edit Route Form** (State/UT, City, Route Number, Operator, Fare ₹, Schedule, Stops list).
   - **Live Bus Control Table** (inline update form for Status, Current Stop, Delay Mins, ETA).
   - **Broadcast Alert Panel** (send manual route/city-wide announcement via SNS + `BusAlerts`).
   - Quick "Run 1 Simulator Step" control + route directory table with Edit/Delete actions.
7. **`templates/login.html` & `templates/register.html`**
   - Clean, centered auth cards matching the transit aesthetic.
   - Helpful demo credential hint box on `login.html` (only shown when local/demo fallback is active or clearly labeled for testing).
   - Client + server validation for email, Indian phone number (`+91` format helper), password confirmation, and State/UT → City selection on `register.html`.

---

### Phase 5: Live GPS Bus Simulator (`bus_simulator.py`)
1. Fetches all active routes and live buses from **DynamoDB** (or falls back to calling `POST /api/buses/update` against a running local Flask server via HTTP when AWS isn't configured, ensuring simulation works both in AWS and locally!).
2. Advances each bus along its stop sequence (reversing direction cleanly at route terminals).
3. Interpolates realistic GPS coordinates (`lat`, `lng`) between stops, calculates ETA based on remaining distance/delay, and randomly transitions occasional buses between `On-Time`, `Delayed`, and `Full` (with realistic delay recovery).
4. **Automated Alert Triggers (with cooldown deduplication):**
   - **Proximity Alert:** Fires when a bus is `2 stops away` from a subscribed/major hub stop (e.g., `"Bus DL-102 is 2 stops away from Rajiv Chowk (ETA: 6 mins)"`).
   - **Delay Alert:** Fires when a bus becomes delayed or delay jumps `>= 10 mins` (e.g., `"Route 45 (Mumbai) delayed by 15 mins near Dadar TT"`).
5. Supports CLI flags:
   - `--interval 10` (seconds between updates, default `10`)
   - `--once` (run a single tick and exit — great for verification/cron)
   - `--mode auto|aws|api` (`auto` tries DynamoDB first, falls back to local API URL `http://127.0.0.1:5000`)
   - `--api-url http://127.0.0.1:5000`

---

### Phase 6: Verification & Zero-Issue Quality Audit
1. **Syntax & Import Check:** Run `python -m py_compile app.py aws_setup.py bus_simulator.py`.
2. **Dependency Check:** Ensure required packages are installed / runnable (document virtual environment setup).
3. **Automated Smoke & Integration Suite:** Run a temporary test script (via Flask test client) validating:
   - All 7 templates render with HTTP `200` (no Jinja errors, missing variables, or 500s).
   - Front page (`/`) explicitly displays **Sign In** and **Sign Up** controls.
   - All 28 States + 8 UTs are represented in the seeded dataset with valid coordinates and INR fares.
   - Search works by route number, source stop, destination stop, intermediate stop, city, and state.
   - Registration, login, invalid password rejection, logout, and RBAC blocking non-admins from `/admin`.
   - Alert subscription creation/deletion, manual admin broadcast, route CRUD, and live bus status updates.
   - `/api/routes`, `/api/routes/<id>/live`, `/api/states-cities`, `/api/alerts`, `/api/buses/update`, and `/health` return valid JSON.
   - `bus_simulator.py --once` executes cleanly without exceptions.
   - Clean fallback behavior verified when AWS credentials are unset.
4. **Live Browser Check:** Optionally launch the server and verify layout, CSS loading, Sign In/Sign Up visibility, interactive search, auto-refresh polling, and zero console/network errors.

---

### Phase 7: AWS EC2 / ALB / Auto Scaling Deployment Guide
*(Documented clearly so you can deploy directly to AWS when ready)*
1. **IAM Role (`CityBusEC2Role`)**
   - Create an EC2 IAM role with inline least-privilege policy granting access only to `BusUsers`, `BusRoutes`, `LiveBuses`, `LiveBuses/index/route_id-index`, `BusAlerts`, and SNS topic `CityBusRouteAlerts`.
   - Attach `CityBusEC2Role` to the EC2 Launch Template.
2. **Provision Cloud Resources**
   - Run `python aws_setup.py --region ap-south-1` once from an admin workstation or bastion host with provisioning permissions.
   - Confirm SNS email/SMS subscriptions in AWS Console (or click verification links sent to subscriber emails).
3. **EC2 Server Setup (Ubuntu 22.04 / Amazon Linux 2023)**
   - Install Python 3, `venv`, `nginx`, and dependencies from `requirements.txt`.
   - Configure environment variables (`/etc/citybus.env` or SSM Parameter Store): `AWS_REGION=ap-south-1`, `FLASK_SECRET_KEY=<strong-random-key>`, `ENABLE_SECURE_COOKIES=true`.
   - Run Gunicorn as a `systemd` service:
     ```bash
     gunicorn --workers 3 --bind 127.0.0.1:8000 app:app
     ```
   - Configure Nginx reverse proxy to forward port `80` → `127.0.0.1:8000` (and serve `/static/` directly).
4. **ALB & Auto Scaling Group (Peak Commute Scaling)**
   - Configure ALB Target Group health check path: `/health` (HTTP `200`, interval `30s`, healthy threshold `2`).
   - Terminate TLS/HTTPS at the ALB using AWS Certificate Manager (ACM).
   - Create ASG Target Tracking policy (e.g., scale out when average CPU > 65%, min `2` instances, max `6` instances across 2 Availability Zones).
5. **Run Simulator as Background Worker**
   - Run `bus_simulator.py --mode aws --interval 15` as a separate `systemd` service on a single designated worker instance (or EventBridge + Lambda in future) to prevent duplicate updates across autoscaled web servers.

---

## Ready for Confirmation

Before creating `requirements.txt`, `aws_setup.py`, `app.py`, `bus_simulator.py`, `templates/`, and `static/css/style.css`, please confirm if you would like to proceed with this plan or adjust any details (such as AWS region, number of routes per state/city, or optional JavaScript separation into `static/js/`).
