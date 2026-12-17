UberFriends

Ride solo, or ride with friends and arrive together.

UberFriends is a location-based ride-sharing platform with a feature regular ride apps don't have: Book with Friends. One person creates a meetup, invites friends by email, and every friend gets their own ride to the same destination. The app tracks all the rides live and notifies the organizer when the whole group has arrived.

Built as a B.E. project (Computer Science and Business Systems, BMS College of Engineering, 2024–25).

Table of contents
The problem
Features
How "Book with Friends" works
Architecture
Tech stack
Project structure
Getting started
Database schema
API reference
Real-time events
Known limitations
Roadmap
Team
The problem

Ride-hailing apps are built for one person, one ride. When friends want to meet somewhere, everyone books separately and there is no way to see who has arrived, who is on the way and who is delayed, so groups fall back to texting each other. UberFriends adds group coordination on top of ordinary individual rides.

Features
Solo rides: book a point-to-point ride with real-time driver matching
Book with Friends: create a meetup, invite friends by email, and track the whole group
Driver matching: nearest available driver within 10 km (Haversine distance), falling back to the nearest driver overall
Fare estimation: base fare + distance fare + service fee + 18% GST, shown as a full breakdown before booking
Real-time notifications: WebSocket push for driver assignment, ride completion, meetup invites and group arrival
Maps integration: Google Places Autocomplete for pickup and drop-off
Auth: JWT-based login with bcrypt-hashed passwords; separate rider and driver roles
Ride history and stats: per-user history, per-status counts, driver earnings dashboard
How "Book with Friends" works

Each friend books an individual ride to a shared destination. It is not a shared vehicle or carpool.

The organizer enters a destination and their own pickup, and invites friends by email.
The system creates the meetup and books the organizer's ride automatically.
Each invitee gets a live invite over WebSocket.
An invitee accepts and gives their own pickup location, which creates their own ride request.
All rides are matched to drivers and tracked in parallel.
When the last accepted participant's ride is completed, the meetup is marked all_arrived and the organizer gets a "Meetup Complete" notification.
Architecture

A modular, service-oriented backend: separate Node.js processes, one port each, sharing a single PostgreSQL database. There is no API gateway in the MVP, so the frontend calls the services directly.

                        ┌──────────────────────────────────────────┐
                        │            Backend services              │
  React + Vite  ──HTTP──┼─▶ Auth Server        :7001               │
  (frontend)    ──HTTP──┼─▶ Client Backend     :8000 ──┐           │
        ▲       ──HTTP──┼─▶ Driver Backend     :8080 ──┤ POST       │
        │                │                             ▼ /send-     │
        └──WebSocket─────┼──────────────▶ Notification Server :9000 │
                         │                              ▲           │
                         │   Queue / Matching Server ───┘           │
                         │   (background worker, polls every 5s)    │
                         └──────────────┬───────────────────────────┘
                                        ▼
                                   PostgreSQL
  Frontend ──▶ Google Maps Places API (autocomplete)
Service	File	Port	Responsibility
Auth Server	auth_server.js	7001	Signup, login, JWT issuing, auto-creates driver profile
Client Backend	backend_client.js	8000	Fare estimates, ride booking/cancellation, meetups, invites, history and stats
Driver Backend	backend_driver.js	8080	Driver status, ride completion, driver stats, meetup-arrival check
Notification Server	notification.js	9000	WebSocket hub plus internal POST /send-notification endpoint
Queue / Matching Server	queuing.js	none	Background worker that matches pending rides to drivers every 5 seconds

Ride flow (solo): POST /book-ride → ride saved as pending → matcher picks the oldest pending ride (FOR UPDATE row lock), finds the nearest available driver, sets the ride to assigned and the driver to not_available → both sides are notified over WebSocket → the driver calls PUT /driver/complete-ride/:id → ride is completed, driver is available again.

Tech stack
Layer	Technology
Frontend	React 19, Vite 7, Tailwind CSS 4, lucide-react
Backend	Node.js, Express 5
Database	PostgreSQL (pg)
Real-time	WebSockets (ws)
Auth	JSON Web Tokens (jsonwebtoken), bcrypt
Maps	Google Maps Platform: Places Autocomplete (@react-google-maps/api)
Project structure
uberfriends2.0/
├── backend/
│   ├── auth_server.js        # Auth service (7001)
│   ├── auth_middleware.js    # authenticateToken JWT middleware
│   ├── backend_client.js     # Rider/meetup service (8000)
│   ├── backend_driver.js     # Driver service (8080)
│   ├── notification.js       # WebSocket + notification endpoint (9000)
│   ├── queuing.js            # Driver-matching worker
│   ├── db.js                 # PostgreSQL connection pool
│   ├── client.js             # CLI rider simulator (testing)
│   ├── driver.js             # CLI driver simulator (testing)
│   └── utils/location.js     # Haversine distance, ETA helpers
└── new tailwind/
    └── first-fe/             # React + Vite frontend
        └── src/
            ├── App.jsx
            └── assets/       # PassengerDashboard, DriverDashboard,
                              # LocationAutocomplete, AcceptInviteModal
Getting started
Prerequisites
Node.js 20.19+ (required by Vite 7) and npm
PostgreSQL 13+
A Google Maps API key with the Maps JavaScript API and Places API enabled
1. Clone
bash
git clone https://github.com/ishani4208/uberfriends2.0.git
cd uberfriends2.0
2. Set up the database

Create a database and tables (see Database schema):

bash
createdb ridesdb
psql ridesdb -f schema.sql      # save the SQL from the schema section as schema.sql

The connection settings are in backend/db.js (host localhost, database ridesdb, port 5432). Edit that file so the user and password match your local Postgres.

3. Install and run the backend
bash
cd backend
npm install

Start each service in its own terminal. Start the Notification Server first, because the other services call it:

bash
node notification.js       # :9000
node auth_server.js        # :7001
node backend_client.js     # :8000
node backend_driver.js     # :8080
node queuing.js            # matching worker (no port)
4. Set up the Google Maps key and run the frontend

The key is read in new tailwind/first-fe/src/assets/LocationAutocomplete.jsx (the Google Maps <script> URL). Replace it with your own key and restrict it to your domains/localhost in Google Cloud Console.

bash
cd "new tailwind/first-fe"
npm install
npm run dev

Open the URL Vite prints (usually http://localhost:5173).

5. Try it
Sign up one Driver account and one or more Passenger accounts.
In the driver portal, go Online. The matcher only considers available drivers that have a location (current_lat / current_lng).
As a passenger, book a ride or create a meetup and invite another passenger's email.
Testing without the UI

Two CLI simulators exercise the full flow, including the WebSocket events:

bash
node client.js     # logs in as a rider, lists invites/rides, listens for events
node driver.js     # logs in as a driver, goes available, listens for new rides
Service URLs (local defaults)
Service	URL
Auth	http://localhost:7001
Client API	http://localhost:8000
Driver API	http://localhost:8080
Notifications (WS + HTTP)	ws://localhost:9000
Database schema

Reconstructed from the project's ER diagram. Verify it against your own database before relying on it.

sql
CREATE TABLE users (
  user_id    SERIAL PRIMARY KEY,
  name       VARCHAR(100),
  email      VARCHAR(255) UNIQUE NOT NULL,
  password   VARCHAR(255) NOT NULL,          -- bcrypt hash
  role       VARCHAR(20),                    -- 'user' | 'driver'
  created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE drivers (
  user_id              INTEGER PRIMARY KEY REFERENCES users(user_id),
  driver_name          VARCHAR(100),
  vehicle_id           VARCHAR(150),
  contact_number       VARCHAR(20),
  location             VARCHAR(100),
  status               VARCHAR(20),          -- available | not_available | offline
  role                 VARCHAR(20),
  current_lat          NUMERIC(10,8),
  current_lng          NUMERIC(11,8),
  current_address      TEXT,
  last_location_update TIMESTAMP,
  updated_at           TIMESTAMP DEFAULT now()
);

CREATE TABLE ride_requests (
  id                 SERIAL PRIMARY KEY,
  user_id            INTEGER REFERENCES users(user_id),
  user_name          VARCHAR(255),
  contact_number     VARCHAR(20),
  source_location    VARCHAR(255),           -- legacy text fields, kept for compatibility
  dest_location      VARCHAR(255),
  source_lat         NUMERIC(10,8),
  source_lng         NUMERIC(11,8),
  source_address     TEXT,
  dest_lat           NUMERIC(10,8),
  dest_lng           NUMERIC(11,8),
  dest_address       TEXT,
  distance_km        NUMERIC(10,2),
  estimated_fare     NUMERIC(10,2),
  actual_fare        NUMERIC(10,2),
  ride_type          VARCHAR(20),            -- standard | premium | shared
  status             VARCHAR(50),            -- pending | assigned | completed | cancelled
  assigned_driver_id INTEGER REFERENCES drivers(user_id),
  driver_distance_km NUMERIC(10,2),
  driver_eta_minutes INTEGER,
  created_at         TIMESTAMP DEFAULT now(),
  updated_at         TIMESTAMP DEFAULT now()
);

CREATE TABLE meetups (
  id               SERIAL PRIMARY KEY,
  organizer_id     INTEGER REFERENCES users(user_id),
  meetup_location  VARCHAR(255),
  meetup_lat       NUMERIC(10,8),
  meetup_lng       NUMERIC(11,8),
  meetup_address   TEXT,
  status           VARCHAR(50),              -- pending | all_arrived | cancelled
  created_at       TIMESTAMP DEFAULT now(),
  updated_at       TIMESTAMP DEFAULT now()
);

CREATE TABLE meetup_invites (
  id                       SERIAL PRIMARY KEY,
  meetup_id                INTEGER REFERENCES meetups(id),
  invitee_id               INTEGER REFERENCES users(user_id),
  status                   VARCHAR(50),      -- pending | accepted | rejected
  invitee_source_location  VARCHAR(255),
  invitee_source_lat       NUMERIC(10,8),
  invitee_source_lng       NUMERIC(11,8),
  invitee_source_address   TEXT,
  created_at               TIMESTAMP DEFAULT now(),
  updated_at               TIMESTAMP DEFAULT now()
);

-- Recommended indexes
CREATE INDEX idx_rides_status_created ON ride_requests (status, created_at);
CREATE INDEX idx_drivers_avail        ON drivers (status, current_lat, current_lng);
CREATE INDEX idx_invites_meetup       ON meetup_invites (meetup_id);
API reference

All endpoints return JSON. Protected routes need Authorization: Bearer <JWT>. Full request/response examples are in the project's Postman collection: https://documenter.getpostman.com/view/46711892/2sB3dSP8Q6

Auth Server (7001)
Method	Endpoint	Description	Auth
POST	/api/signup	Register a rider or driver (drivers also get a drivers row)	No
POST	/api/login	Returns { token, user }	No
Client Backend (8000)
Method	Endpoint	Description
POST	/estimate-fare	Distance, ETA and fare breakdown
POST	/book-ride	Create a pending ride request
DELETE	/rides/:ride_id/cancel	Cancel a pending or assigned ride
GET	/rides/current	Current pending/assigned ride with driver details
GET	/rides/history	Paginated history with per-status counts
GET	/rides/stats	Aggregate ride statistics
POST	/meetups/create	Create a meetup, book the organizer's ride, send invites
GET	/meetups/invites/pending	Invites awaiting your response
POST	/meetups/invites/:id/respond	Accept (with pickup location) or reject
GET	/meetups/:id/status	Meetup state and invite counts
DELETE	/meetups/:id/cancel	Cancel the meetup and its rides
Driver Backend (8080)
Method	Endpoint	Description
PUT	/driver/status	Set available / not_available / offline
POST	/drivers/register	Register a driver profile
PUT	/driver/complete-ride/:ride_id	Complete a ride (assigned driver only)
GET	/driver/current-ride	The driver's active ride
GET	/driver/stats	Completed rides, earnings, status breakdown
GET	/driver/rides	Driver's ride history
Notification Server (9000)
Protocol	Endpoint	Description
WebSocket	ws://localhost:9000	Connect, then send {"type":"register","id":"client_123"} (or driver_45)
POST	/send-notification	Internal only. Body: { "targetId": "client_123", "payload": {...} }
Fare calculation
tripFare = baseFare + (ratePerKm × distanceKm)
subtotal = tripFare + serviceFee
gst      = subtotal × 18%
total    = subtotal + gst

Example: 5.18 km → base ₹50 + distance ₹77.70 + service fee ₹10 = ₹137.70 subtotal, GST ₹24.79, total ₹162.49.

Real-time events
Audience	Event types
Passengers	ride_assigned, ride_completed, ride_cancelled_by_driver, ride_cancelled_by_meetup, new_meetup_invite, meetup_invite_accepted, meetup_invite_rejected, meetup_all_arrived, meetup_cancelled
Drivers	new_ride_assigned, ride_cancelled_by_client, ride_cancelled_by_meetup, driver_available

Example payload:

json
{
  "type": "ride_assigned",
  "message": "Driver X is on the way!",
  "ride": { "id": 123 },
  "driver": { "driver_name": "X", "vehicle_id": "KA-01-1234" }
}
Known limitations

This is an MVP. These are known and documented in the project report:

Matching throughput: the matcher polls every 5 s and handles one ride per tick (about 12 rides/min).
WebSocket state is in memory, so the Notification Server runs as a single instance only.
No payment integration, so /book-ride creates a request without any pre-authorization.
No re-queue on driver rejection or timeout. A ride can stay assigned if the driver never acts.
Meetup completion only counts in-app rides. Someone who arrives another way never triggers "all arrived".
No caching layer, API versioning, rate limiting or idempotency keys.
Google Maps autocomplete is not debounced, so it can call the API on every keystroke.
Internal service calls are unauthenticated. /send-notification trusts the local network.
Not deployed. It runs locally only.
Roadmap
Event-driven matching (RabbitMQ or Redis) instead of polling
Redis Pub/Sub so the Notification Server can scale horizontally
PostGIS or Redis GEO for nearest-driver lookups; read replicas for history queries
Payment gateway (Razorpay or Stripe) with pre-authorization
Debounced autocomplete and cached routes to cut Maps API cost
Manual meetup check-in for participants who don't ride through the app
Surge pricing, in-app driver–passenger chat, scheduled meetups
Deployment: Vercel (frontend) plus cloud hosting for the services and managed PostgreSQL
Kubernetes autoscaling at larger scale
