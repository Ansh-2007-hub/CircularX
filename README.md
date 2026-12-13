# CircularX

**Give old electronics a second life.**

CircularX is an e-waste platform for households, offices and recycling hubs. Upload a photo or a CSV of devices, let the app recognise the item and estimate the metals inside it, book a doorstep pickup or a hub drop-off, and see the recovered material move through an inventory and a bulk-buyer marketplace.

React + Vite client, Express server, mock-first data so the whole flow runs without a database.

---

## Modules

| Module | What it does | Where |
|---|---|---|
| 🔍 **AI recognition** | Upload an image (or a CSV of many items). The client runs MobileNet in the browser, matches the label to device types, and the server returns a condition, a material breakdown (gold, silver, copper, aluminium, plastic, battery) and an estimated value. | `client/src/pages/AIRecognition.jsx`, `server/routes/ai.js` |
| 📅 **Pickup and drop scheduler** | Pick doorstep pickup or a partner hub, a date from a calendar, a time slot, and a map location. A QR code is generated for hub check-in. | `client/src/pages/Scheduler.jsx`, `server/routes/schedule.js` |
| 📊 **Inventory dashboard** | Total items, material recovered, stock for sale and revenue. Sortable table with status badges. | `client/src/pages/Dashboard.jsx`, `server/routes/inventory.js` |
| 🛒 **Marketplace** | Available recycled lots with quantity selection and a purchase request flow. | `server/routes/marketplace.js` |
| 🔔 **Notifications** | Updates for bookings and purchase requests. | `server/routes/notifications.js` |
| 💳 **Payment** | Demo payment route for marketplace orders. | `server/routes/payment.js` |

## Screens

`Splash` → `Login` → `Home` → `AIRecognition` / `Scheduler` / `Dashboard`

## Architecture

```mermaid
flowchart LR
    subgraph Client
      R[React 18 + Vite]
      T[MobileNet / TFJS<br/>runs in the browser]
      L[Leaflet map]
    end
    subgraph Server
      E[Express API :3001]
      AI[routes/ai.js]
      S[routes/schedule.js]
      I[routes/inventory.js]
      M[routes/marketplace.js]
      P[routes/payment.js]
    end
    R --> T
    R --> L
    R -->|/api/*| E
    E --> AI
    E --> S
    E --> I
    E --> M
    E --> P
```

The client calls the API through `client/src/services/api.js`. In development Vite proxies `/api` to `http://localhost:3001`.

## API

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/ai/recognize` | Recognise one uploaded item and value it |
| `POST` | `/api/ai/batch-recognize` | Recognise a CSV batch |
| `GET` | `/api/ai/devices` | List recognised devices |
| `POST` | `/api/schedule/create` | Create a pickup or drop-off booking |
| `GET` | `/api/schedule/bookings` | List bookings |
| `GET` | `/api/schedule/hubs` | Partner hub locations |
| `GET` | `/api/inventory` | Inventory list |
| `POST` | `/api/inventory/add` | Add an item |
| `PUT` | `/api/inventory/:id` | Change item status |
| `GET` | `/api/inventory/dashboard/metrics` | Dashboard numbers |
| `POST` | `/api/marketplace/request` | Request a bulk purchase |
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
| `GOOGLE_APPLICATION_CREDENTIALS` | Google vision or maps features |

No variable is required for the demo flow. Recognition, valuation, scheduling and inventory all run on mock data in `server/data`.

## Project layout

```text
.
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/         # Splash, Login, Home, AIRecognition, Scheduler, Dashboard
│   │   ├── services/      # api.js
│   │   ├── styles/
│   │   └── context/
│   └── vite.config.js
├── server/
│   ├── routes/            # ai, schedule, inventory, marketplace, notifications, payment
│   ├── data/              # mock devices, hubs, inventory
│   └── index.js
└── SPEC.md                # product and UI specification
```

## Design language

Deep teal `#0D4F4F`, amber `#F5A623` and eco green `#2ECC71` on a light grey base. Sora for headings, DM Sans for body, JetBrains Mono for values. Cards use a 12 px radius and a soft teal shadow.

## Limits

- Recognition is a browser model plus a rule set, not a trained e-waste classifier. Treat the value as an estimate.
- Data is in memory on the server, so a restart clears it. Swap `server/data` for a database to persist.
- Payment and notifications are demo routes, not live integrations.

## License

Private project. All rights reserved.
