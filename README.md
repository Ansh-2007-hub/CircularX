# CircularX

**Give old electronics a second life.**

CircularX is an e-waste platform for households, offices and recycling hubs. Upload a photo or a CSV of devices, get a device type with a material breakdown and an estimated value, book a doorstep pickup or a hub drop-off, and see the recovered material move through an inventory and a bulk-buyer marketplace.

React + Vite client, Express server, mock data so the whole flow runs without a database.

---

## Modules

| Module | What it does | Where |
|---|---|---|
| 🔍 **Device recognition** | Upload an image or a CSV. The server matches the file against a price catalogue of phones, laptops, tablets, watches, cars, consoles, drones and appliances. Each match returns a condition, a material breakdown (gold, silver, copper, aluminium, plastic, battery and more) and an estimated value. A CSV is parsed row by row. | `client/src/pages/AIRecognition.jsx`, `server/routes/ai.js` |
| 📅 **Pickup and drop scheduler** | Choose doorstep pickup or a partner hub, a date, a time slot and a location on a Leaflet map. The server returns a booking with a QR code image for hub check-in. | `client/src/pages/Scheduler.jsx`, `server/routes/schedule.js` |
| 📊 **Inventory dashboard** | Total weight, recovered gold, silver, copper, aluminium and plastic, CO2 and energy saved, landfill diverted, stock and revenue. Inventory has filters and sorting. | `client/src/pages/Dashboard.jsx`, `server/routes/inventory.js` |
| 🛒 **Marketplace** | Available lots by category, item detail and a purchase request flow. | `server/routes/marketplace.js` |
| 🔔 **Notifications** | Booking and purchase updates, unread count, pickup reminders and a summary mail route. | `server/routes/notifications.js` |
| 💳 **Payment** | Wallet, invoice and payment routes for marketplace orders. | `server/routes/payment.js` |

## Screens

`Splash` → `Login` → `Home` → `AIRecognition` / `Scheduler` / `Dashboard`

## Architecture

```mermaid
flowchart LR
    subgraph Client
      R[React 18 + Vite]
      L[Leaflet map]
    end
    subgraph Server
      E[Express API :3001]
      AI[routes/ai.js<br/>catalogue match]
      S[routes/schedule.js<br/>QR code]
      I[routes/inventory.js]
      M[routes/marketplace.js]
      P[routes/payment.js]
    end
    R --> L
    R -->|/api/*| E
    E --> AI
    E --> S
    E --> I
    E --> M
    E --> P
```

The client calls the API through `client/src/services/api.js`. Vite serves on port 5173 and proxies `/api` to `http://localhost:3001`.

## API

Every router is mounted under `/api`. `ai.js` and `serpApiRoutes` share the `/api/ai` prefix.

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/ai/recognize` | Recognise one uploaded file and value it |
| `POST` | `/api/ai/recognize-multiple` | Recognise several uploaded files |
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

## Run locally

Two terminals, or two commands.

**Server**

```bash
cd server
npm install
cp .env.example .env       # optional for the demo; the API works with mock data
npm start                  # http://localhost:3001
```

**Client**

```bash
cd client
npm install
npm run dev               # http://localhost:5173
```

The full specification is in [SPEC.md](./SPEC.md): colours, type scale, components, mock data and acceptance criteria.

### Environment (server)

| Variable | Needed for |
|---|---|
| `PORT` | API port. Default `3001`. |
| `BASE44_API_KEY` | Optional Base44 access |
| `BASE44_APP_ID` | Optional Base44 app |
| `IMGBB_API_KEY` | Image hosting for uploaded photos |
| `GOOGLE_APPLICATION_CREDENTIALS` | Google services |

No variable is required for the demo flow.

## Project layout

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

`SPEC.md` sets deep teal `#0D4F4F`, amber `#F5A623` and eco green `#2ECC71` on a light grey base, with Sora for headings, DM Sans for body and a 12 px card radius with a soft teal shadow.

## Limits

- Recognition is a **catalogue lookup by file name**, not an image classifier. `@tensorflow/tfjs` and `@tensorflow-models/mobilenet` are installed but the client does not use them yet. An unknown file name falls back to a default entry.
- Values are estimates from a hard-coded price table in Indian rupees.
- Inventory and bookings mutate in-memory mock arrays. A server restart clears them. There is no database.
- Payment, invoice and email routes are demo endpoints, not live integrations.
- Login is a screen in the client, not an auth service.

## License

Private project. All rights reserved.
