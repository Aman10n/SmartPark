# SmartPark AI

A real-time smart-parking prototype that combines an interactive operations dashboard, simulated IoT telemetry, edge vehicle detection, WebSockets, and demand-based pricing.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/Edge_AI-YOLOv8-5C3EE8)

## Why it matters

Urban parking systems often lack a unified view of occupancy, entry events, sensor health, and pricing. SmartPark demonstrates how edge and sensor events can be collected through a gateway and translated into a live operational interface.

## Highlights

- Live 48-space parking map across four zones
- WebSocket updates through Socket.IO
- Simulated ground-sensor and ALPR event streams
- Dynamic pricing based on facility utilization
- Manual controls for entries, exits, surge mode, and camera outages
- Analytics for occupancy, activity, and simulated revenue
- Optional Python edge and sensor clients that publish through REST

## Architecture

```mermaid
flowchart LR
    EDGE[Edge AI and sensors] -->|REST telemetry| GW[Node.js gateway]
    GW -->|WebSockets| UI[Operations dashboard]
    GW --> PRICE[Pricing and facility state]
```

| Component | Responsibility |
| --- | --- |
| `server/server.js` | Express API, facility state, pricing, WebSockets, and built-in simulators |
| `index.html`, `css/`, `js/` | Real-time responsive operations dashboard |
| `edge-ai/main.py` | YOLOv8 vehicle detection and simulated plate-event publishing |
| `iot-sensors/virtual_sensors.py` | Simulated LoRaWAN-style spot telemetry |

## Run the complete demo

### Prerequisite

- Node.js 18+

### Start

```bash
git clone https://github.com/Aman10n/SmartPark.git
cd SmartPark
npm install
npm start
```

Open `http://localhost:3000`. The Node.js gateway automatically starts the built-in sensor and ALPR simulators.

## Optional external simulators

The standalone Python modules can publish to a running gateway.

### IoT sensor client

```bash
cd iot-sensors
pip install -r requirements.txt
python virtual_sensors.py
```

### Edge AI client

```bash
cd edge-ai
pip install -r requirements.txt
python main.py
```

## API surface

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/alpr` | Publish a vehicle entry or exit event |
| `POST` | `/api/spots` | Publish a parking-space state change |
| WebSocket | `init_state` | Send complete state to a new dashboard client |
| WebSocket | `spot_update` | Broadcast a spot change |
| WebSocket | `pricing_update` | Broadcast recalculated pricing |

## Simulation boundaries

- The bundled demo generates synthetic plates, occupancy events, and revenue.
- The optional edge client runs YOLOv8 vehicle detection on sample imagery; license-plate text is simulated rather than produced by a trained OCR model.
- REST and WebSocket controls are intentionally open for local demonstration. Add authentication, validation, rate limiting, persistence, and restricted CORS before any real deployment.
- Pricing output is a prototype calculation, not a billing system.

## Deployment

The gateway is compatible with platforms that run `npm start` and provide a `PORT` environment variable. Because WebSockets are required, verify persistent WebSocket support on the selected host.

## Path to production

A production implementation would replace the simulators with authenticated ESP32/magnetometer nodes, real camera feeds, a trained ALPR pipeline, persistent storage, device health monitoring, and role-based operator access.

## Author

Built by [Aman Koley](https://github.com/Aman10n).
