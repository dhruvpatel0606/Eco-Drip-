<div align="center">

  <img src="./assets/icon.png" alt="Eco-Drip Logo" width="110" style="border-radius: 24px;" />

  # ECO-DRIP
  ### *Precision agriculture, automated — an IoT & AI-powered smart irrigation platform built for Arduino UNO R4 WiFi, Web & Android.*

  [![React](https://img.shields.io/badge/React-19.2-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
  [![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_%26_Auth-3FCF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
  [![Capacitor](https://img.shields.io/badge/Capacitor-8_Android-119EFF?style=flat-square&logo=capacitor&logoColor=white)](https://capacitorjs.com/)
  [![Arduino](https://img.shields.io/badge/Hardware-Arduino_UNO_R4_WiFi-00979D?style=flat-square&logo=arduino&logoColor=white)](https://docs.arduino.cc/hardware/uno-r4-wifi/)
  [![License](https://img.shields.io/badge/License-MIT-48DFAD?style=flat-square&labelColor=0C1524)](LICENSE)

  Monitor live soil moisture, temperature, humidity, AQI, and evapotranspiration across every grow zone.<br />
  Automate pump cycles safely with **Sentinel AI™ Autopilot**, rain-skip weather intelligence, and multi-layered hardware safeguards.<br />
  Diagnose crop stress in real time with a multilingual **Neural Botanist** supporting English, Hindi, and Gujarati — on Web, PWA, and Android.

  [Overview](#an-intelligent-command-center-for-smart-irrigation) • [How it works](#how-it-works) • [Mobile Experience](#mobile-experience-android--pwa) • [Architecture](#system-architecture--hardware) • [Install](#install) • [Tech Stack](#supported-tech-stack) • [Documentation](#documentation)
  <br />
  <br />
</div>

<p align="center">
  <img src="./readme-assets/hero-dashboard.png" alt="Eco-Drip Command Center Dashboard" width="100%">
</p>

## An intelligent command center for smart irrigation
Most DIY irrigation setups stop at a raw relay timer or a serial monitor printout. Keeping real crops thriving without wasting water takes far more: live environmental context, resilient wireless hardware bridges, weather-aware scheduling, hard safety limits that prevent over-watering when a sensor faults, and instant botanical guidance right in the field.

**Eco-Drip** is a full-stack IoT smart irrigation platform designed and built by **DHRUV PATEL**. It connects **Arduino UNO R4 WiFi** sensor nodes over **WiFi Mesh** or **USB Web Serial** to a **React 19 + TypeScript** dashboard, backed by **Node.js / Express**, **Supabase PostgreSQL**, and a multi-model AI advisory layer — packaged cleanly as both an installable **Progressive Web App (PWA)** and a native **Capacitor 8 Android APK**.

---

## How it works

### 1. Secure Access & Smart Hub Onboarding
Sign in with email & password, Google OAuth, or 6-digit OTP verification powered by the Express authentication backend. First-time growers are guided through a quick setup wizard to configure their farm type, soil profile, location, and default units.
<div align="center">
  <img src="./readme-assets/login-auth.png" alt="Eco-Drip Login & Authentication" width="85%">
</div>
<br />

### 2. Live Weather, ET Index & Hydraulic Control
Open the **Home** dashboard *(see full hero preview at the top of this page)* for an immediate environmental snapshot: live temperature, wind speed, **AQI**, **evapotranspiration (`ET`) index**, rainfall status, and a 5-day weather forecast. Trigger an instant **Hydraulic Core** manual override or run a full ecosystem **Health Audit** directly from the main deck.
<br />

### 3. Mesh Network Nodes & Hardware Bridge
Manage every grow zone from the **Nodes** terminal. Connect directly to your **Arduino UNO R4 WiFi** via **USB Bridge (Web Serial)** on desktop or **Wireless Link (WiFi HTTP polling)** on mobile and Android APK. Toggle the main pump, monitor per-zone moisture telemetry bars, configure auto-pilot trigger thresholds, and track battery, solar health, pH, and NPK metrics.
<div align="center">
  <img src="./readme-assets/nodes-grid.png" alt="Eco-Drip Mesh Network & IoT Nodes" width="85%">
</div>
<br />

### 4. EcoMap — 3D Holographic Zone Topology
Switch to the **Eco Map** view inside the Nodes terminal to visualize every deployed sensor node in a glowing isometric 3D spatial grid—surfacing real-time soil moisture, pH, ambient temperature, and signal fidelity at a glance.
<div align="center">
  <img src="./readme-assets/ecomap-3d.png" alt="EcoMap 3D Holographic Spatial Topology" width="85%">
</div>
<br />

### 5. Sentinel AI™ Autonomous Autopilot
**Eco-Drip Sentinel AI™** continuously evaluates smoothed sensor telemetry and safely operates your pump with zero guesswork. Inspect the **Governance Pipeline**, **AI Specialist Swarm**, **Live Execution Log**, **Explainable AI (XAI)** breakdowns, and **Live Analytics** charts directly inside the autonomous command deck.
<div align="center">
  <img src="./readme-assets/autopilot-core.png" alt="Eco-Drip Sentinel AI Autopilot Core" width="85%">
</div>
<br />

### 6. Neural Botanist AI & Live Voice Mode
Ask crop-specific irrigation, pest, or soil pH questions in **English, Hindi, or Gujarati**. Attach leaf photos, browse persistent chat history synced to Supabase, tap quick diagnostic pills, or launch **Live AI** for hands-free voice & camera botanical consultation.
<div align="center">
  <img src="./readme-assets/ai-advisor.png" alt="Eco-Drip Neural Botanist AI Advisor" width="85%">
</div>
<br />

### 7. Species Index & Foliage Optics Scanner
Explore curated crop care profiles with filterable categories (`Grain`, `Fruit`, `Vegetable`, `Spice`, `Medicinal`, `Succulent`, `Flower`, `Tree`, `Irrigation`) covering NPK ratios, pH ranges, ideal soil, harvest timelines, pests, and trilingual descriptions. Switch to **Optics** to scan foliage photos for disease and stress diagnostics.
<div align="center">
  <img src="./readme-assets/discovery-scan.png" alt="Eco-Drip Species Index & Foliage Scanner" width="85%">
</div>
<br />

### 8. Weather-Aware Irrigation Planner
Build recurring weekly or date-specific watering cycles per zone with start times, durations, and active day toggles. When precipitation is detected in the 5-day forecast, **Rain Skip** automatically suspends scheduled cycles until soil moisture stabilizes — eliminating wasted water.
<div align="center">
  <img src="./readme-assets/planner.png" alt="Eco-Drip Smart Irrigation Planner" width="85%">
</div>
<br />

### 9. EcoHub Community & Water-Saving Milestones
Earn XP from smart irrigations and hardware actions, level up your grower profile, compete on the **Global Rank** leaderboard by liters saved, and unlock sustainability **Milestones**.
<div align="center">
  <img src="./readme-assets/community-ecohub.png" alt="Eco-Drip EcoHub Community Leaderboard" width="85%">
</div>

---

## Mobile Experience (Android & PWA)
Built mobile-first with safe-area padding, bottom tab navigation, native local notifications, camera/geolocation plugins, and dark/light theme support — ready to install as a **PWA** or deploy as an **Android APK** via **Capacitor 8**.

<table align="center">
  <tr>
    <td align="center" width="33%">
      <img src="./readme-assets/mobile-dashboard.png" alt="Mobile Dashboard" width="100%"><br />
      <sub><b>Dashboard</b> — live weather, ET &amp; pump override</sub>
    </td>
    <td align="center" width="33%">
      <img src="./readme-assets/mobile-history.png" alt="Mobile Analytics & Insights" width="100%"><br />
      <sub><b>Insights &amp; Logs</b> — Recharts water usage &amp; savings</sub>
    </td>
    <td align="center" width="33%">
      <img src="./readme-assets/mobile-autopilot.png" alt="Mobile Sentinel AI Autopilot" width="100%"><br />
      <sub><b>Sentinel AI™</b> — mobile autonomous control deck</sub>
    </td>
  </tr>
</table>

---

## System Architecture & Hardware

```mermaid
flowchart LR
    subgraph HW["Hardware Layer"]
        S["Moisture (A0) · DHT11 (D2)<br/>LCD I2C (SDA/SCL) · Relay (D13)"]
        A["Arduino UNO R4 WiFi"]
        S --> A
    end

    subgraph APP["Client App (Web / PWA / Android APK)"]
        UI["React 19 + TypeScript + Tailwind v4"]
        AP["Sentinel AI™ Autopilot<br/>(Rolling Avg · Cooldown · Hysteresis)"]
        UI <--> AP
    end

    subgraph BE["Backend & Cloud"]
        EX["Express 5 + WebSocket (/api/live)"]
        SB["Supabase PostgreSQL & Auth"]
        AI["Gemini / Groq AI + Weather APIs"]
        EX <--> AI
    end

    A <-->|"WiFi HTTP / USB Serial"| UI
    UI <-->|"REST & WS"| EX
    UI <-->|"Realtime Sync & Logs"| SB
```

### Sentinel AI™ Safety Guardrails
Every autonomous irrigation cycle in `App.tsx` passes five deterministic hardware-protection checks before energizing the relay:

| Safeguard | Implementation | Purpose |
|---|---|---|
| **Sensor Fault Detection** | Flags stuck readings (`>= 8` identical consecutive values) or out-of-range (`< 0%` / `> 100%`) | Prevents runaway pumping from disconnected or frozen probes |
| **5-Reading Rolling Average** | Smooths moisture spikes across the last 5 samples before evaluation | Eliminates false triggers caused by transient electrical noise |
| **10-Minute Cooldown** | Enforces a `600s` minimum gap (`600,000 ms`) between autonomous runs | Allows water to percolate into root zones before re-measuring |
| **Daily Safety Cap** | Hard stops after `6` autonomous cycles OR `600s` total runtime per day | Guarantees a hard upper bound on water consumption |
| **Hysteresis Recovery** | Locks re-arming until rolling moisture reaches `targetMoisture + 5%` | Prevents rapid relay chatter around the trigger threshold |

> **Dynamic Duration Formula:** When triggered, runtime scales automatically with soil deficit and ambient temperature evaporation:  
> `duration = max(3, round(5 + (targetMoisture - rollingAvg) × 0.4 + tempAdjustment))` seconds

### Arduino UNO R4 WiFi Wiring

| Component | Arduino UNO R4 WiFi Pin | Notes |
|---|---|---|
| **LCD 16×2 (I2C)** | `SDA` / `SCL` | Displays live moisture & pump status locally |
| **Soil Moisture Sensor** | `A0` | Analog moisture telemetry input |
| **DHT11 Temp & Humidity** | `D2` | Ambient temperature & humidity reading |
| **Pump Relay Module** | `D13` | Triggers water pump via `WATER_ON` / `WATER_OFF` |

> **Note:** On Android APKs, USB Web Serial is disabled by Android OS security — use **Wireless Link** over the same `2.4 GHz` WiFi network.

### Backend API Endpoints (`server.ts`)

| Endpoint | Method | Description |
|---|---|---|
| `/api/auth/send-otp` | `POST` | Sends 6-digit OTP verification via Email or WhatsApp |
| `/api/auth/verify-otp` | `POST` | Validates OTP code with expiration handling |
| `/api/ai/advice` | `POST` | Generates telemetry-grounded irrigation recommendations |
| `/api/ai/chat` | `POST` | Multi-turn Neural Botanist chat endpoint (supports media) |
| `/api/ai/botany` | `POST` | Queries structured botanical species profiles |
| `/api/ai/foliage` | `POST` | Analyzes leaf images for disease and nutrient stress |
| `/api/health` | `GET` | Server health & readiness check |
| `/api/live` | `WS` | WebSocket gateway for real-time **Live AI** audio streaming |

---

## Install
Run **Eco-Drip** locally in just a few steps.

1. **Clone and install dependencies** *(Node.js 18+ recommended)*
   ```bash
   git clone https://github.com/dhruvpatel0606/Eco-Drip-.git
   cd Eco-Drip-
   npm install
   ```

2. **Configure environment variables**
   Copy `.env.example` to `.env` and fill in your credentials:
   ```env
   # Supabase Configuration
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

   # Weather API
   VITE_OPENWEATHER_API_KEY=your_openweather_api_key

   # Google Gemini AI (Backend)
   GEMINI_API_KEY=your_gemini_api_key
   ```

3. **Start the development server** *(Express + Vite middleware on port `3000`)*
   ```bash
   npm run dev
   ```

4. **Build for production or Android APK** *(optional)*
   ```bash
   # Build production web bundle
   npm run build
   npm run preview

   # Sync web build into the Capacitor Android project
   npx cap sync android
   npx cap open android
   ```

---

## Product highlights

**Dual Hardware Connectivity**
Seamlessly switch between direct USB Web Serial (`9600` baud) for desktop bench testing and local WiFi HTTP polling (`/status`) for deployed field nodes and Android APKs.

**Trilingual Botanical Intelligence**
Full UI manual, crop profiles, AI Botanist chat, and Live AI voice recognition tailored for **English**, **Hindi (`हिन्दी`)**, and **Gujarati (`ગુજરાતી`)**.

**PDF Reports & Actionable Analytics**
Tracks daily liters used, estimated water saved, irrigation trigger mix (`Manual` / `Scheduled` / `AI`), moisture stability, and device health — with downloadable **jsPDF** reports straight from Settings.

---

## Supported Tech Stack

| Core Frontend | Styling & Charts | Backend, Auth & AI | Mobile & Hardware |
|---|---|---|---|
| React `19.2` | Tailwind CSS `v4` | Node.js & Express `5` | Capacitor `8` (Android) |
| TypeScript `5.8` | Framer Motion `11` | Supabase (PostgreSQL) | Arduino UNO R4 WiFi |
| Vite `6.2` | Recharts `3.6` | Google Gemini AI / WebSockets | Web Serial & Local WiFi |
| Lucide Icons | jsPDF & AutoTable | Nodemailer & Weather APIs | PWA Manifest & Service |

<br />

## Documentation
- **`App.tsx`**: Core application shell, navigation tabs, Supabase realtime sync, hardware USB/WiFi bridge, and the **Sentinel AI™** safeguard loop.
- **`server.ts`**: Express 5 backend hosting OTP auth, protected AI endpoints, health checks, Vite dev integration, and the `/api/live` WebSocket gateway.
- **`aiCore.ts`**: Client-side facade for irrigation advice, botanist chat, species lookup, and foliage image analysis.
- **`components/Dashboard.tsx`**: Weather/ET/AQI command center, Hydraulic Core manual override, Health Audit, and crop cards.
- **`components/DevicesList.tsx` & `components/EcoMap.tsx`**: Grow-zone node management, pump controls, and 3D holographic mesh visualization.
- **`components/AutopilotCore.tsx`**: Autonomous OS UI with governance pipeline, AI specialist swarm, XAI view, live execution logs, and charts.
- **`components/AIAdvisor.tsx` & `components/LiveAI.tsx`**: Multi-turn Neural Botanist chat, Supabase history browser, and live voice/camera assistant.
- **`components/Discovery.tsx`**: Multilingual species index and foliage optics scanner.
- **`components/Planner.tsx`**: Weekly/date-based irrigation scheduler with weather-driven rain-skip protection.
- **`components/HistoryLog.tsx`**: Interactive Recharts analytics for water consumption, savings, moisture stability, and event logs.
- **`components/Community.tsx`**: EcoHub leaderboard and sustainability milestones.
- **`components/Settings.tsx`**: Profile manager, dark/light theme, EN/HI/GU operations manual, Arduino wiring reference, and PDF report export.
- **`src/lib/`**: Core services (`aiService.ts`, `supabase.ts`, `weather.ts`, `activity.ts`).
- **`lib/`**: Capacitor native helpers (`notifications.ts`, `permissions.ts`, `utils.ts`).
- **`android/`**: Native Capacitor Android project ready to compile in Android Studio.
- **`readme-assets/`**: Screenshots featured throughout this README.

## Project Structure

```text
Eco-Drip-/
├── App.tsx                  # App shell, hardware bridge & Autopilot engine
├── server.ts                # Express 5 backend & /api/live WebSocket server
├── aiCore.ts                # AI advisory & foliage diagnostic facade
├── types.ts                 # Shared TypeScript interfaces
├── components/              # Dashboard, Nodes, EcoMap, AIAdvisor, LiveAI, Planner, etc.
├── src/lib/                 # Core services (AI, Supabase, weather, activity)
├── lib/                     # Native notifications, permissions & utilities
├── hooks/                   # Custom React hooks
├── public/                  # PWA manifest, audio worklet, privacy & terms
├── assets/ & icons/         # App icons & splash assets
├── android/                 # Capacitor 8 Android project
├── readme-assets/           # README screenshots
└── capacitor.config.ts      # Native mobile configuration
```

---

## Report a bug & contribute
Open an issue on GitHub with reproduction steps, device/browser details, and any screenshots or sensor logs. Pull requests for new sensor integrations, crop profiles, UI polish, and documentation improvements are always welcome.

## License
This project is licensed under the [MIT License](LICENSE).

<div align="center">
  <br />
  Designed &amp; Built with care by <a href="https://github.com/dhruvpatel0606"><strong>DHRUV PATEL</strong></a>
</div>
