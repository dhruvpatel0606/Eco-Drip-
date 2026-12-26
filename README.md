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
  Diagnose crop stress in real time with a multilingual **Neural Botanist** supporting English, Hindi, and Gujarati — crafted mobile-first for Android & PWA.

  [Overview](#an-intelligent-command-center-for-smart-irrigation) • [App Screens](#app-screens-mobile-view) • [Architecture](#system-architecture--hardware) • [Install](#install) • [Tech Stack](#supported-tech-stack) • [Documentation](#documentation)
  <br />
  <br />
</div>

<table align="center">
  <tr>
    <td align="center" width="33%">
      <img src="./readme-assets/mobile-dashboard.png" alt="Eco-Drip Mobile Dashboard" width="100%"><br />
      <sub><b>Dashboard</b> — weather, ET index, AQI &amp; pump override</sub>
    </td>
    <td align="center" width="33%">
      <img src="./readme-assets/mobile-autopilot.png" alt="Eco-Drip Sentinel AI Autopilot" width="100%"><br />
      <sub><b>Sentinel AI™</b> — autonomous control &amp; safeguards</sub>
    </td>
    <td align="center" width="33%">
      <img src="./readme-assets/mobile-history.png" alt="Eco-Drip Insights & Analytics" width="100%"><br />
      <sub><b>Insights &amp; Logs</b> — Recharts usage &amp; water saved</sub>
    </td>
  </tr>
</table>

## An intelligent command center for smart irrigation
Most DIY irrigation setups stop at a raw relay timer or a serial monitor printout. Keeping real crops thriving without wasting water takes far more: live environmental context, resilient wireless hardware bridges, weather-aware scheduling, hard safety limits that prevent over-watering when a sensor faults, and instant botanical guidance right in the field.

**Eco-Drip** is a full-stack IoT smart irrigation platform designed and built by **DHRUV PATEL**. It connects **Arduino UNO R4 WiFi** sensor nodes over **WiFi Mesh** or **USB Web Serial** to a mobile-first **React 19 + TypeScript** app, backed by **Node.js / Express**, **Supabase PostgreSQL**, and a multi-model AI advisory layer — packaged cleanly as both an installable **Progressive Web App (PWA)** and a native **Capacitor 8 Android APK**.

---

## App Screens (Mobile View)

### 1. Secure Access & Grower Terminal
Sign in with email & password, Google OAuth, or 6-digit OTP verification powered by the Express backend. Manage your grower profile, XP level, OLED dark/light theme, EN/HI/GU operations manual, Arduino wiring guide, and **jsPDF** report exports inside **Terminal**.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./readme-assets/mobile-login.png" alt="Eco-Drip Mobile Login" width="280"><br />
      <sub><b>Login &amp; Auth</b> — email, Google OAuth &amp; OTP verification</sub>
    </td>
    <td align="center" width="50%">
      <img src="./readme-assets/mobile-settings.png" alt="Eco-Drip Terminal Settings" width="280"><br />
      <sub><b>Terminal &amp; Profile</b> — OLED theme, manual &amp; PDF exports</sub>
    </td>
  </tr>
</table>
<br />

### 2. Mesh Network Nodes & 3D EcoMap
Manage every grow zone from the **Nodes** terminal — link Arduino UNO R4 WiFi hardware via **USB Bridge (Web Serial)** or **Wireless Link (WiFi HTTP polling)**, toggle the main pump, tune per-zone moisture trigger thresholds, and switch to the glowing isometric **EcoMap 3D Topology** for live spatial awareness.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./readme-assets/mobile-nodes.png" alt="Eco-Drip Mesh Network Nodes" width="280"><br />
      <sub><b>Nodes Terminal</b> — live moisture bars &amp; auto-pilot sliders</sub>
    </td>
    <td align="center" width="50%">
      <img src="./readme-assets/mobile-ecomap.png" alt="EcoMap 3D Holographic Topology" width="280"><br />
      <sub><b>EcoMap 3D</b> — holographic zone status &amp; signal fidelity</sub>
    </td>
  </tr>
</table>
<br />

### 3. Neural Botanist AI & Species Index
Chat with the **Neural Botanist** in **English, Hindi, or Gujarati** with live telemetry insights, photo attachments, and hands-free **Live AI** voice mode. Browse the **Species Index** (`Grain`, `Fruit`, `Vegetable`, `Spice`, `Medicinal`, `Succulent`, `Flower`, `Tree`, `Irrigation`) or launch **Optics** for AI foliage diagnostics.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./readme-assets/mobile-ai.png" alt="Eco-Drip Neural Botanist AI" width="280"><br />
      <sub><b>Neural Botanist</b> — telemetry-aware advice &amp; Live AI</sub>
    </td>
    <td align="center" width="50%">
      <img src="./readme-assets/mobile-discovery.png" alt="Eco-Drip Species Index & Scanner" width="280"><br />
      <sub><b>Discovery &amp; Optics</b> — species library &amp; foliage scan</sub>
    </td>
  </tr>
</table>
<br />

### 4. Weather-Aware Planner & EcoHub Community
Schedule recurring weekly or date-based watering cycles per zone with automatic **Rain Skip** suspension whenever precipitation appears in the 5-day forecast. Earn XP from smart irrigation runs and climb the **EcoHub** global water-saving leaderboard.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="./readme-assets/mobile-planner.png" alt="Eco-Drip Smart Irrigation Planner" width="280"><br />
      <sub><b>Smart Planner</b> — active cycles &amp; rain-skip protection</sub>
    </td>
    <td align="center" width="50%">
      <img src="./readme-assets/mobile-community.png" alt="Eco-Drip EcoHub Community" width="280"><br />
      <sub><b>EcoHub</b> — global rank leaderboard &amp; milestones</sub>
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

    subgraph APP["Client App (Android APK / PWA / Web)"]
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

**Mobile-First Android & PWA Design**
Native safe-area spacing, floating bottom navigation bar, OLED-optimized dark theme, local push notifications, camera & geolocation plugins — ready to run in any mobile browser or build as an APK with Capacitor 8.

**Dual Hardware Connectivity**
Seamlessly switch between direct USB Web Serial (`9600` baud) for desktop bench testing and local WiFi HTTP polling (`/status`) for deployed field nodes and Android APKs.

**Trilingual Botanical Intelligence**
Operations manual, crop profiles, AI Botanist chat, and Live AI voice recognition tailored for **English**, **Hindi (`हिन्दी`)**, and **Gujarati (`ગુજરાતી`)**.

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
- **`readme-assets/`**: Mobile-view app screenshots featured throughout this README.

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
├── readme-assets/           # Mobile-view README screenshots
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
