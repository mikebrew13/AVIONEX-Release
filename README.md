# AVIONEX — Virtual FO

**AVIONEX — Virtual FO** is an automated Virtual First Officer (Copilot) assistant for **Microsoft Flight Simulator 2020 & 2024**, supporting the **PMDG Boeing 737 Series**, **PMDG Boeing 777 Series**, and **Asobo Cessna 172 Skyhawk** in a single lightweight application with automatic aircraft detection.

---

## Supported Aircraft
- **PMDG Boeing 737 Series** (`737-800NG` and other PMDG 737 variants — MSFS 2020 & 2024)
- **PMDG Boeing 777 Series** (`777-300ER`, `777F`, `777-200ER`, `777-200LR` — MSFS 2020 & 2024)
- **Asobo Cessna 172 Skyhawk** (`G1000` & `Classic` — MSFS 2020 & 2024)

---

## Key Features

### 1. Boeing FCOM Crew Role Presets & Crew Flow Guide
- **One-Click Crew Role Presets** directly on the Flight Deck:
  - **I am PF (`AI = PM`)**: You fly as *Pilot Flying*, while AVIONEX performs all *Pilot Monitoring* flows and checklists in accordance with the Boeing FCOM.
  - **I am PM (`AI = PF`)**: AVIONEX handles *Pilot Flying* automation and speaks **16 PF verbal commands** (*Flaps*, *Gear Up/Down*, *Baro STD/QNH*, *10,000 ft*, *After Landing*, *Shutdown*) for you to execute as *Pilot Monitoring*.
  - **Full AI (`PF + PM`)**: End-to-end automation from *Preflight* through *Shutdown*.
- **Fully Customizable**: Every individual flow and automation toggle can still be customized in **Settings** (automatically switching the badge to **Custom**).
- **Bilingual Crew Flow Guide (ID / EN)**: Built-in interactive **Flow Guide** modal inside the app detailing PF vs. PM responsibilities for both Boeing 737 and Boeing 777.

### 2. Full-Auto SOP, Checklists & Cockpit Management (Boeing 737 & 777)
- **Automatic Flight Phase Progression**: Seamless transitions from *Preflight* → *Before Start* → *Engine Start* → *After Start* → *Before Taxi* → *Before Takeoff / Line-Up* → *Takeoff* → *Climb* → *Cruise* → *Descent* → *Approach* → *Landing* → *After Landing* → *Shutdown*.
- **Airline SOP & PMDG 777 Electronic Checklist (ECL)**:
  - Realistic Boeing airline SOP flows with configurable **Transition Altitude**, **Transition Level**, **QNH hPa**, and **NADP 2** noise abatement departure procedures.
  - Boeing 777 (`77W` & `77F`) checklists aligned 100% with the **PMDG 777 Electronic Checklist (ECL)** sequence.
- **SimBrief OFP + Auto CDU / MCP Preflight**:
  - Fetches your latest SimBrief OFP and automatically programs the CDU: `POS INIT` + IRS/ADIRU, `RTE` (prioritizing PMDG Native Uplink with automatic fallback), `DEP` (Runway + SID), `ARR` (STAR + Approach), **Auto-Cleanup `ROUTE DISCONTINUITY`**, `PERF INIT`, `N1 LIMIT / THRUST LIM`, `TAKEOFF REF` (`V1/VR/V2`, Flaps, Trim), and **Overhead Pressurization** synchronization (`FLT ALT` / `LAND ALT` on 737 and `AUTO` verification on 777).
- **Auto Engine Start & Flight Control Check**:
  - Automatic Engine 2 → Engine 1 start sequence (737 motored start; 777 EEC Autostart with Packs `AUTO`).
  - **Automated Flight Control Check** (*Elevator*, *Aileron*, *Rudder*) performed smoothly after pushback stops and before the *Before Taxi Checklist*.
- **Intelligent In-Flight & Systems Automation**:
  - **Auto-Gear**, **Auto-Flaps** (weight-aware with closed-loop readback verification), **Auto-Speedbrake Arm**, **Auto-APU Start** after landing, and **Flight Directors OFF** during *After Landing*.
  - **Airborne MCP Heading Sync**: Continuously synchronizes the MCP Heading/Track bug to your stabilized flight path while tracking lateral navigation (`LNAV` / `VOR/LOC` / `APP`) after every turn.
  - **Airborne MCP Altitude Intervention**: Automatically presses `ALT INTV` (737) / *Altitude Knob Push* (777) whenever the Copilot changes MCP Altitude in flight.
  - **EFIS BARO Minimums**: Exact automatic or manual UI minimums dialing with automatic **Minimums Reset (`MINS RST`)** during *After Landing*.
  - **Smart Cabin Signs & Exterior Lights**: Full-flight **Logo Light** lifecycle (*Preflight* → `10,000 ft` → *Parking Stand*), plus real-time detection of **`NO PORTABLE DEVICES`** panels (ON on the ground, OFF above 10,000 ft, ON again below 10,000 ft) vs. classic **`NO SMOKING`** panels (kept continuously ON throughout the flight).
- **Switch-State Protection & SDK Auto-Configurator**: Checks every switch position before acting (`[SKIP]`) so already-configured systems are never toggled off, and helps verify PMDG SDK broadcast settings (`EnableDataBroadcast` & `EnableCDUBroadcast`).

### 3. Interactive Airport Taxi Planner & Auto-Taxi
- **Interactive Airport Map**: Displays runways, taxiways, and parking gates/stands with live traffic/occupancy indicators, shortest-path routing, and optional ATC-assigned taxiway sequences.
- **Runway Crossing Hold Short**: Automatically holds short with Parking Brake SET before crossing any active runway and waits for your **Cross RWY ✓** clearance confirmation.
- **Line-Up Modes & Manual Taxi Detection**: Supports both *Direct Line-Up* and *Full Backtrack*, plus automatic **Manual Taxi Detection** (triggers *Line-Up Flow* upon entering the departure runway and turns *Taxi Light OFF* when turning into a parking stand for marshaller safety).

### 4. Auto Takeoff & Smart Landing (Boeing 737 & 777)
- **Auto Takeoff**: Automated `TOGA` → 3D runway centerline tracking (NavData + SimConnect Scenery Sync) → smooth rotation → Autopilot engagement (`CMD A` / `AP L`).
- **Smart Landing**: Supports ILS and RNAV approaches with 500 ft AGL takeover, *Stabilized Approach Monitor* (1,000 ft / 500 ft AGL), dynamic smooth flare, centerline rollout to a full stop, and automatic/manual **Go-Around Flow**.

### 5. Asobo Cessna 172 Skyhawk & Dedicated Auto Circuit Pattern
- **Pure SimConnect Driver**: Works out of the box on both Cessna 172 G1000 and Classic with zero `.ini` setup required.
- **Complete Ground Operations**: Separated *Preflight* and *Start Engine* flows (Avionics Bus 1 & 2, Fuel Selector `BOTH`, Aux Fuel Pump, Pitot Heat, Cabin PWR 12V, Takeoff Trim, exterior lights), **Auto-Taxi** with **180° Stand Swing-Out (`Auto` / `Left` / `Right`)**, and **Auto Orbit Left / Right**.
- **Dedicated Auto Circuit Pattern Page**:
  - Full VFR traffic pattern automation (*Arm* during taxi → auto-engage on *Line-Up* → *Upwind* → *Crosswind* → *Downwind* → *Base* → *Final* → smooth centerline landing).
  - Supports **Touch & Go**, **Low Pass**, **Stop & Go**, **Full Stop**, and **Go Around** (manual UI button + automatic short-final safety guard).
  - Features a live top-down SVG traffic pattern visualizer, automatic current airport detection, live pattern controls (**Extend Upwind/Downwind**, **Turn Crosswind**, **Base for Final**), **Manual Circuit Altitude (`AGL` / `MSL`)**, and **Manual Speed (`65–115 kt`)**.

### 6. 100% Offline Neural Voice Pack (1,699 Clips)
- Runs completely **offline** with no API keys or internet connection required:
  - **Zan** (*Male FO — Indonesian / English*) & **Citra** (*Female FO — Indonesian / English*)
  - **Alex** (*Male FO — Full English*) & **Sarah** (*Female FO — Full English*)
- Includes **bilingual Cabin Crew PA** (Indonesian & English) and natural English pronunciation for aviation acronyms (`QNH`, `IRS`, `ADIRU`, `APU`, `MCP`, `FMC`, `CDU`, `ILS`, `VREF`, `TCAS`, `TO/GA`, etc.).

### 7. User Experience & Automatic Self-Updater
- **Automatic Background Self-Updater**: Silently checks GitHub Releases for updates, downloads lightweight **App-Only Patch** packages with **SHA-256** integrity verification, and installs cleanly without interrupting an active flight.
- **Mini HUD Overlay**: Compact transparent *Always-On-Top* bar that docks neatly in the corner of your MSFS screen.
- **Lightweight & Clean UI**: Full English aviation status interface, automatic aircraft-specific tab isolation (Boeing vs. Cessna 172), and minimal CPU/RAM overhead.

---

## Installation & Getting Started
1. Download the latest installer **`AVIONEX-Setup-vX.X.X.exe`** from the [GitHub Releases](https://github.com/mikebrew13/AVIONEX-Release/releases/latest) page.
2. Run the installer and follow the setup wizard *(no additional runtime installation required)*.
3. Load your aircraft (**PMDG 737**, **PMDG 777**, or **Asobo Cessna 172**) in **MSFS 2020** or **MSFS 2024**.
4. Launch **AVIONEX**, select your preferred **Crew Role** and First Officer voice, and click **Connect MSFS**.
5. For existing users, updates can be installed automatically via **Settings → Check for Updates**.

---

## Release Notes & Support
- See [CHANGELOG.md](CHANGELOG.md) for the complete version history.
- If you enjoy flying with AVIONEX, you can support ongoing development via **[Ko-fi](https://ko-fi.com/mikhawardhana)** or **QRIS** (available from the **Support** button in the app footer).
