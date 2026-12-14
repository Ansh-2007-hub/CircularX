<div align="center">
  <img src=".github/assets/banner.png" alt="CircularX banner" width="100%" />
</div>

<h1 align="center">CircularX</h1>

<p align="center"><b>Give old electronics a second life.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=20232A" alt="React 18" />
  <img src="https://img.shields.io/badge/Express-API-000000?logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Map-Leaflet-199900?logo=leaflet&logoColor=white" alt="Leaflet" />
</p>

<p align="center">
  <a href="#modules">Modules</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#api">API</a> ·
  <a href="#limits">Limits</a>
</p>

---

CircularX is an e-waste platform for households, offices and recycling hubs. Upload a photo or a CSV of devices. Get a device type, a material breakdown and an estimated value. Book a doorstep pickup or a hub drop-off. Then follow the recovered material through inventory and a bulk-buyer marketplace.

The whole flow runs without a database: the server answers from a mock catalogue, so you can demo it offline.

## At a glance

| | |
|---|---|
| **Type** | Two-tier web app (client + API) |
| **Client** | React 18, Vite, Leaflet, Recharts |
| **Server** | Express on port 3001, in-memory mock data |
| **Spec** | [`SPEC.md`](./SPEC.md) — colours, components, acceptance criteria |

## Modules

| Module | What it does |
|---|---|
| **Device recognition** | Upload an image or a CSV. The server matches the file against a price catalogue of phones, laptops, tablets, watches, cars, consoles, drones and appliances, and returns a condition, a material breakdown (gold, silver, copper, aluminium, plastic, battery) and an estimated value. |
| **Pickup scheduler** | Doorstep pickup or a partner hub, with a date, a time slot and a location on a Leaflet map. The server returns a booking with a QR code for hub check-in. |
| **Inventory dashboard** | Total weight, recovered metals, CO₂ and energy saved, landfill diverted, stock and revenue, with filters and sorting. |
| **Marketplace** | Available lots by category, item detail, and a purchase request flow. |
| **Notifications** | Booking and purchase updates, unread count, pickup reminders, a summary mail route. |
| **Payment** | Wallet, invoice and payment routes for marketplace orders. |

## Architecture

```mermaid
flowchart LR
    subgraph Client
      R[React 18 + Vite :5173]
      L[Leaflet map]
    end
    subgraph Server
      E[Express :3001]
      AI[ai.js<br/>catalogue match]
      S[schedule.js<br/>QR code]
      I[inventory.js]
      M[marketplace.js]
      P[payment.js]
    end
    R --> L
    R -->|/api/*| E
    E --> AI
    E --> S
    E --> I
    E --> M
    E --> P
```

The client calls the API through `client/src/services/api.js`. Vite proxies `/api` to `http://localhost:3001`.

## Quick start

**Server**

```bash
cd server
npm install
cp .env.example .env       # optional for the demo
npm start                  # http://localhost:3001
```

**Client** (second terminal)

```bash
cd client
npm install
npm run dev               # http://localhost:5173
```

Screens: `Splash` → `Login` → `Home` → `AIRecognition` / `Scheduler` / `Dashboard`.

## Configuration

| Variable | Needed for |
|---|---|
| `PORT` | API port. Default `3001` |
| `BASE44_API_KEY` | Optional base44 access |
| `BASE44_APP_ID` | Optional base44 app |
| `IMGBB_API_KEY` | Image hosting for uploaded photos |
| `GOOGLE_APPLICATION_CREDENTIALS` | Google services |

No variable is required for the demo flow.

## API

Every router is mounted under `/api`. `ai.js` and `serpApiRoutes` share the `/api/ai` prefix.

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/ai/recognize` | Recognise one uploaded file and value it |
| `POST` | `/api/ai/recognize-multiple` | Recognise several files |
| `GET` | `/api/ai/device-types` | Supported device types |
| `GET` | `/api/ai/recent-searches` | Recent searches |
| `GET` | `/api/ai/search-stats` | Search counters |
| `POST` | `/api/ai/analyze-by-category` | Value a category from client predictions |
| `POST` | `/api/ai/search-internet` | Web search for a device |
| `POST` | `/api/ai/google-lens` | Google Lens lookup for an image URL |
| `GET` | `/api/schedule/hubs` | Partner hubs near a position |
| `GET` | `/api/schedule/slots/:date` | Free slots for a date |
| `POST` | `/api/schedule/create` | Create a booking, returns a QR code |
| `GET` | `/api/schedule/bookings` | List bookings |
| `GET` | `/api/schedule/bookings/:id` | One booking |
| `GET` | `/api/inventory` | Inventory list with filters |
| `GET` | `/api/inventory/metrics` | Dashboard numbers |
| `POST` | `/api/inventory/add` | Add an item |
| `PUT` | `/api/inventory/:id` | Update an item |
| `DELETE` | `/api/inventory/:id` | Remove an item |
| `POST` | `/api/inventory/record-search` | Count a search |
| `POST` | `/api/inventory/record-sale` | Record a sale |
| `GET` | `/api/marketplace/items` | Items for sale |
| `GET` | `/api/marketplace/items/:id` | One item |
| `GET` | `/api/marketplace/categories` | Item categories |
| `POST` | `/api/marketplace/request` | Request a purchase |
| `GET` | `/api/notifications` | Notifications |
| `GET` | `/api/notifications/unread-count` | Unread count |
| `POST` | `/api/notifications/mark-read/:id` | Mark one as read |
| `POST` | `/api/notifications/mark-all-read` | Mark all as read |
| `POST` | `/api/notifications/schedule-pickup-reminder` | Schedule a reminder |
| `POST` | `/api/notifications/send-summary` | Send a summary |
| `GET` | `/api/notifications/upcoming-pickups` | Upcoming pickups |
| `GET` | `/api/payment/payment-methods` | Available methods |
| `GET` | `/api/payment/wallet/:userId` | Wallet balance |
| `POST` | `/api/payment/wallet/add-funds` | Add funds |
| `POST` | `/api/payment/process-payment` | Pay for an order |
| `POST` | `/api/payment/validate-payment` | Validate a payment |
| `POST` | `/api/payment/create-invoice` | Create an invoice |
| `GET` | `/api/payment/invoices/:userId` | Invoices for a user |
| `GET` | `/api/payment/invoice/:id` | One invoice |
| `GET` | `/api/payment/stats` | Payment stats |
| `POST` | `/api/payment/green-credits/add` | Add green credits |
| `GET` | `/api/health` | Health check |

## Project structure

```text
.
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/         # Splash, Login, Home, AIRecognition, Scheduler, Dashboard
│   │   ├── services/      # api.js
│   │   └── context/
│   └── vite.config.js
├── server/
│   ├── routes/            # ai, serpapi, schedule, inventory, marketplace, notifications, payment
│   ├── data/              # mockData.js: devices, hubs, inventory
│   └── index.js
└── SPEC.md                # product and UI specification
```

## Design language

`SPEC.md` sets deep teal `#0D4F4F`, amber `#F5A623` and eco green `#2ECC71` on a light grey base, with Sora for headings, DM Sans for body, a 12 px card radius and a soft teal shadow.

## Limits

- Recognition is a **catalogue lookup by file name**, not an image classifier. `@tensorflow/tfjs` and `@tensorflow-models/mobilenet` are installed but unused. An unknown file name falls back to a default entry.
- Values are estimates from a hard-coded price table in Indian rupees.
- Inventory and bookings mutate in-memory arrays. A restart clears them. There is no database.
- Payment, invoice and email routes are demo endpoints, not live integrations.
- Login is a screen, not an auth service.

## License

Private project. All rights reserved.
