# AI enabled IoT Vehical Tracking & Theft Prevention system

A real-time, open-source **IoT Vehicle Tracking & Theft Prevention System** built using **Node-RED**, **MQTT (HiveMQ)**, **Worldmap**, **Node-RED Dashboard**, **Telegram Bot**, and **ESP32 + NEO-6M GPS**. Designed with automotive fail-safe principles, live map visualization, geofencing, remote ignition lock/unlock, and instant theft alerts.

---

## Abstract

Vehicle theft is a rapidly growing concern worldwide, while commercial GPS tracking solutions remain expensive and locked behind monthly subscriptions. This project presents an **AI enabled IoT Vehical Tracking & Theft Prevention system** that provides real-time GPS location tracking, speed monitoring, live Worldmap plotting, geofence breach detection, forced-ignition theft detection, and instant Telegram/Email alerts using free, open-source technologies. The system communicates over the lightweight **MQTT** protocol (`broker.hivemq.com:1883`), visualizes live telemetry on **Node-RED Dashboard** and **Worldmap**, archives valid GPS history to **Firebase Realtime Database**, and enforces fail-safe remote engine locking (`OFF (LOCKED)` / `ON (UNLOCKED)`).

---

## Features

- **Live GPS Tracking:** Real-time latitude and longitude telemetry streamed over MQTT (`vehicle/MH01/location`).
- **Speed Monitoring:** Live `0–120 km/h` speed gauge on the Node-RED Dashboard.
- **Live Map (Worldmap):** Real-time car marker plotting on `http://localhost:1880/worldmap` (Green when Engine ON, Red when Engine OFF).
- **Geofence Alert:** Uses the **Haversine formula** to measure distance from Home (`19.0760, 72.8777`) and trigger `GEOFENCE_BREACH` if the vehicle leaves the safe zone while locked.
- **Theft Detection:** Multi-level detection covering movement while locked, geofence breach, and forced-ignition attempts (`FORCED_IGNITION_ATTEMPT`), automatically updating Dashboard Engine status to **`OFF (LOCKED)`**.
- **Engine Lock / Unlock:** Safe remote ignition control (`OFF (LOCKED)` / `ON (UNLOCKED)`) with high-speed safety interlock (never locks above `5 km/h`).
- **Telegram Alert:** Instant theft and geofence notifications via Telegram Bot (`@BotFather`) with clickable Google Maps location links and 2-minute anti-spam cooldown (plus Gmail backup).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend & Flow Engine** | Node-RED |
| **Messaging Protocol** | MQTT (HiveMQ Public Broker — `broker.hivemq.com:1883`) |
| **Live Telemetry UI** | Node-RED Dashboard (`node-red-dashboard`) |
| **Live GPS Map** | Worldmap (`node-red-contrib-web-worldmap`) |
| **Instant Notifications** | Telegram Bot (`node-red-contrib-telegrambot`) & Email (`node-red-node-email`) |
| **Cloud Storage** | Firebase Realtime Database (REST API) |
| **Edge Hardware (Optional / Phase 1)** | ESP32 DevKit V1 + NEO-6M GPS + 1-Channel 5V Relay (NC Fail-Safe) + LM2596 Buck Converter |

---

## How It Works

```text
[ESP32 + NEO-6M GPS / Test Inject Nodes]
        │  MQTT Publish (vehicle/MH01/location, status, alert)
        ▼
[HiveMQ MQTT Broker (broker.hivemq.com:1883)]
        │
        ▼
[Node-RED Flow (flows/node-red-flow.json)]
   ├── Parse Location ──────► Dashboard UI (/ui: Speed, Lat, Lon, Engine)
   │                    └───► Live Worldmap (/worldmap: Vehicle MH01 Marker)
   ├── Geofence Check ──────► Haversine Distance -> GEOFENCE_BREACH Alert
   ├── Forced Ignition ─────► 3 Consecutive Speed Increases While Locked -> Alert
   ├── Firebase Save ───────► Archives Valid GPS to /history/MH01/{timestamp}
   └── Format Alert Message ► Telegram Bot + Gmail Backup + Updates Engine to OFF (LOCKED)
```

---

## Project Structure

```text
AI-enabled-IoT-Vehical-Tracking-Theft-Prevention-system/
├── flows/
│   └── node-red-flow.json      # Exported Node-RED flow (ready to import)
├── docs/
│   └── screenshots/            # Project screenshots (Dashboard, Map, Flow, Alerts)
│       ├── dashboard-on.png
│       ├── dashboard-locked.png
│       ├── map-mumbai.png
│       ├── node-red-flow.png
│       └── debug-theft-alert.png
├── .gitignore
└── README.md
```

---

## How to Run

### 1. Install Node-RED & Required Packages
Make sure **Node.js (LTS)** is installed, then run:
```bash
npm install -g --unsafe-perm node-red
```

Install the required Node-RED palette packages (via **Menu ☰ → Manage palette → Install** or terminal):
```bash
cd ~/.node-red
npm install node-red-dashboard node-red-contrib-web-worldmap node-red-contrib-telegrambot node-red-node-email
```

### 2. Start Node-RED & Import Flow
1. Start Node-RED:
   ```bash
   node-red
   ```
2. Open the Node-RED Editor at **http://localhost:1880**.
3. Click **Menu (☰) → Import → select a file to import** and choose `flows/node-red-flow.json`.
4. *(Optional)* Double-click `Telegram Alert Sender` to add your `@BotFather` token and update `YOUR_CHAT_ID` inside `Format Alert Message`.
5. Click the red **Deploy** button.

### 3. Open Dashboard & Live Map
- **Dashboard UI:** http://localhost:1880/ui
- **Live Worldmap:** http://localhost:1880/worldmap

### 4. Test Without Hardware (Built-In Inject Nodes)
1. **Press `Test Fake GPS (Home - Engine ON)`:**
   - Dashboard (`/ui`) updates to **Speed: `45 km/h`**, **Latitude: `19.076000`**, **Longitude: `72.877700`**, **Engine: `ON (UNLOCKED)`**.
   - Worldmap (`/worldmap`) displays the **Green Vehicle MH01 car marker** at Mumbai (`19.076, 72.8777`).
2. **Press `Test Geofence Alert`:**
   - Sends location `(19.20, 73.00)` far from Home with Engine `OFF`, moves the marker to red on `/worldmap`, and triggers a `GEOFENCE_BREACH` alert.
3. **Press `Test Theft Alert`:**
   - Sends `{"alert":"theft","engine":"FORCED"}` on `vehicle/MH01/alert`, triggers the formatted Theft Alert, and updates Dashboard Engine status to red **`OFF (LOCKED)`**.

---

## Screenshots

### 1. Dashboard — Engine ON (Unlocked)
![Dashboard ON](docs/screenshots/dashboard-on.png)

### 2. Dashboard — Engine OFF (Locked / Theft Triggered)
![Dashboard LOCKED](docs/screenshots/dashboard-locked.png)

### 3. Live Vehicle Map — Mumbai (`19.076, 72.8777`)
![Map Mumbai](docs/screenshots/map-mumbai.png)

### 4. Live Vehicle Map — Marker Popup Telemetry
![Map Mumbai Popup](docs/screenshots/map-mumbai-popup.png)

### 5. Node-RED Flow Architecture
![Node-RED Flow](docs/screenshots/node-red-flow.png)

### 6. Debug / Theft Alert Output
![Debug Theft Alert](docs/screenshots/debug-theft-alert.png)

---

## Future Scope

- **AI Route & Anomaly Prediction:** Train machine learning models on historical Firebase GPS data to detect unusual driving times, unexpected route deviations, and risky driving behavior automatically.
- **SIM800L / 4G GSM Cellular Module:** Add cellular data and SMS fallback so the vehicle stays tracked anywhere without relying on Wi-Fi.
- **ESP32 Deep Sleep Mode (~10 µA):** Drastically cut parked battery consumption from ~57%/week to <0.1%/week using motion-interrupt wakeups.
- **Dedicated Mobile App (Flutter / React Native):** Native push notifications, trip replay, and biometric engine lock/unlock.

---

## Conclusion

The **AI enabled IoT Vehical Tracking & Theft Prevention system** demonstrates how affordable, open-source IoT tools (**Node-RED**, **MQTT**, **Worldmap**, **Firebase**, and **Telegram**) can deliver a reliable, real-time vehicle tracking and anti-theft solution with zero subscription fees. With live speed and coordinate visualization, Haversine geofencing, instant theft alerts, and fail-safe engine lock logic, the system provides a strong foundation ready for real-world deployment and future AI enhancements.
