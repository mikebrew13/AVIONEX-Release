# Changelog — AVIONEX Virtual FO

Format versi mengikuti **Semantic Versioning (`vMAJOR.MINOR.PATCH`)**:
- **PATCH (`v0.1.1`)**: Perbaikan bug, tuning landing/flare/centerline, atau koreksi voice kecil.
- **MINOR (`v0.2.0`)**: Penambahan fitur baru (misalnya SOP baru, mode pesawat baru, callout/flow baru).
- **MAJOR (`v1.0.0`)**: Rilis stabil penuh atau perubahan arsitektur besar.

Untuk menaikkan versi di masa depan, cukup ubah `<VersionPrefix>` di [Directory.Build.props](Directory.Build.props) — versi pada `AVIONEX.exe`, seluruh DLL, UI aplikasi, dan nama file installer akan ikut berubah otomatis.

---

## [v0.3.3] — 2026-12-12
### Fixed
- **Boeing 737 & Boeing 777 Approach Flaps & MCP Speed Deceleration Schedule (Prevents High-Speed Unstable Go-Arounds):**
  - Fixed a deadlock where the aircraft captured the ILS/Glideslope or descended in `MCP SPD` mode at ~210 kt with Flaps 1 and Copilot waited for IAS ≤ 200 kt / ≤ 185 kt without ever dialing MCP Speed down — leaving the aircraft at 210 kt / Flaps 1 all the way to 500 ft and triggering Auto Go-Around.
  - Copilot now proactively steps MCP Speed down across every flap stage (never dialing faster than a slower speed already selected by the Captain):
    - **Boeing 737:** Flaps 1 (`~VREF+50` / ~187 kt) → Flaps 5 (`~VREF+35` / ~172 kt, placard VFE 250 kt) → Gear Down & Flaps 15 (`VREF+20`, placard VFE 200 kt) → Flaps 25 (`VREF+12`, VFE 190 kt) → Landing Flaps 30/40 (`VREF+5` / VAPP).
    - **Boeing 777:** Flaps 1 (`~VREF+55`) → Flaps 5 (`~VREF+38`) → Flaps 15 (`~VREF+25`) → Gear Down & Flaps 20 (`VREF+20`, VFE 195 kt) → Flaps 25 (`VREF+10`) → Landing Flaps 30 (`VREF+5` / VAPP).
  - Added a **Fast-Approach Early Gear & Speed Decel Safety Net** below 2,400 ft AGL: if IAS is still above the Flaps 15/20 placard speed (> 195 kt), Copilot immediately drops Landing Gear (huge drag) and dials MCP Speed to `VREF+20` so IAS safely decelerates below placard limits before deploying Flaps 15/20.
  - Added **Pilot Monitoring Preset PF MCP Speed Step-Down**: when the user flies as PM (`AutoFlapsExtendApproach = OFF`, `AutoSmartLanding = ON`), AVIONEX as PF now actively steps MCP Speed down through every approach stage.
  - Hardened PMDG 737 `SetMcpSpeedAsync` with double-check `SPD INTV` retry whenever the MCP IAS window stays blank in VNAV.
- **Stabilized Approach 500 ft & 1,000 ft Callout Accuracy:**
  - Verified landing flaps configuration (`≥ Flaps 25`), gear down & locked, sink rate, and airspeed (`≤ VREF + tolerance`) at both 1,000 ft and 500 ft gates so Copilot never falsely announces `"Five hundred, stabilized."` during an unstabilized high-speed approach.
- **Auto-Taxi Arrival Vacate Selection, Remote Gate Pre-Planning & Stable Gate Lock:**
  - Upgraded `TaxiRoutePlanner.PlanArrivalRouteToGate` with speed-aware rollout braking distance, forward-rolling occupied-runway weights, and same-side vacate preference (+runway-crossing avoidance penalty) so arriving aircraft roll directly to a clean exit on the **gate's side** instead of vacating onto the opposite side and looping back across the runway.
  - Enabled **Remote / Airborne Taxi-In Planning**: opening the Taxi Map during Cruise, Descent, or Approach automatically loads the destination airport, frames the map tightly on the airport, lets you select an expected landing runway + gate + ATC taxiways with a live vacate preview, and saves your Arrival Plan (`Save Arrival Plan → Gate`) so it stays ready upon landing.
  - Fixed selected Arrival Gate resetting or jumping: removed modal-reopen gate wiping and replaced 5 Hz live-ownship gate-list re-sorting with static map-load/alphanumeric sorting so your chosen gate stays locked.
- **Prevented Premature Shutdown Flow at Runway Crossing Hold Short:**
  - `AfterLanding` no longer triggers **Shutdown Flow** whenever Auto-Taxi is active (e.g., when Auto-Taxi sets the Parking Brake at a runway crossing Hold Short) or during manual taxi when Parking Brake is set near a runway or outside a parking gate while engines are still running.

---

## [v0.3.2] — 2026-12-12
### Fixed
- **VNAV Path Monitoring & FMC `DRAG REQUIRED` Speedbrake Control (PMDG 737 & PMDG 777):**
  - Added live VNAV Vertical Path Deviation (`VERT DEV`: `HI`/`LO`/`+`/`-`/`ON PATH`) parsing from PMDG CDU `DES` & `PROG` pages (`PfdTargetSpeedResolver.TryParseCduVnavVertDevFt`) and automatic non-intrusive switching of the monitored FO CDU to `VNAV DES` during Descent so both live `TGT SPD` and `VERT DEV` are continuously available.
  - Speedbrake now deploys when **HIGH on VNAV Path** (`≥ +450 ft`, or `≥ +250 ft` with `DRAG REQUIRED`) provided IAS is not >5 kt below target speed, as well as on high-speed `DRAG REQUIRED` alerts (e.g., `≥ 295 kt` above 10,500 ft or `≥ 255 kt` below 10,500 ft) even before `VNAV DES` is opened — fixing flights where `DRAG REQUIRED` at 332+ kt was skipped while `AUTOPILOT AIRSPEED HOLD VAR` was blank in VNAV.
  - Retracts Speedbrake cleanly once back **ON PATH** (`≤ +100 ft`) and speed is controlled, or immediately if IAS drops `> 6 kt` below target speed.
- **Auto-Taxi Route Planner — 100% Clickable & Manually Enterable Taxiways:**
  - Made **every** non-runway taxiway segment clickable on the map — including **unnamed MSFS scenery taxiways** (via clickable `@node` map via-points with amber `VIA` pins routed directly by `TaxiRoutePlanner`), plus inferred names on unnamed bridge segments and included named apron/parking lanes.
  - Added `pointerEvents="none"` to runway pavement, runway centerlines, and planned route overlays so taxiways underneath can never be blocked from clicks.
  - Fixed manual ATC taxiway input to preserve hyphenated names (`N-1`, `A-2`, `T-12`), added normalized fuzzy & prefix-family matching (`N1` ↔ `N-1` / `TWY N1`, `NP` → `NP1`/`NP2`), live chip filtering, and clear visual feedback for scenery-unmatched tokens.
- **PMDG 737 Center Fuel Tank Protection (Ground & In-Flight Cruise):**
  - Reads live Center Tank fuel quantity directly from MSFS SimConnect (`FUEL TANK CENTER QUANTITY` gallons → lbs) plus PMDG `FUEL_annunLOWPRESS_Ctr` lights so an empty Center Tank (`< 1,000 lbs`) never activates Center Fuel Pumps on the ground (and forces them OFF if accidentally left ON).
  - Continuously monitors Center Tank fuel during Climb, Cruise, and Descent on Boeing 737 and automatically switches BOTH Center Fuel Pumps **OFF** once the Center Tank empties (`≤ 150 lbs` or sustained dual `LOW PRESSURE`).
- **PMDG 737 Automatic Lower DU Blank After Before Taxi Checklist:**
  - Automatically turns OFF / blanks the Boeing 737 Lower DU (`ENG → SYS → SYS` homing sequence) once both engines are stabilized and the **Before Taxi Checklist** completes.
- **PMDG 777 EFIS Minimums Down-Slew Reliability:**
  - Extended Stage C LVar adaptive pulse duration past PMDG's 10 Hz update window when dialing down so low minimums converge reliably to ±1 ft.

---

## [v0.3.1] — 2026-12-12
### Fixed
- **Live PFD/MFD Target Speed Reading & Speedbrake Guard (PMDG 737 & PMDG 777):**
  - Added `PfdTargetSpeedResolver` and SimConnect live target speed telemetry (`AIRSPEED MACH`, `AUTOPILOT AIRSPEED HOLD VAR`, `AUTOPILOT MACH HOLD VAR`, `AUTOPILOT MACH HOLD`) plus live FMC CDU `DES` (`TGT SPD`) and `LEGS` speed constraint parsing so AVIONEX reads the aircraft's actual PFD/MFD target speed even when the MCP speed window is blanked in VNAV.
  - Prevented both FMC `DRAG REQUIRED` speedbrake automation and Smart Landing speed control from deploying Speedbrake when IAS is already slower than or near the PFD/MFD target speed (removed the hardcoded `210 kt` fallback during VNAV).
  - Speedbrake now retracts immediately once IAS slows down to the PFD/MFD target speed (`+2–3 kt`), even if `DRAG REQUIRED` remains displayed in the CDU scratchpad.
- **EFIS Minimums `RADIO (RA)` vs `BARO` Distinction (PMDG 737 & PMDG 777):**
  - Added an inline **`BARO` / `RA`** mode selector directly beside the **Mins (ft)** input in the UI (`50–15,000 ft` for BARO DA/MDA MSL; `10–1,000 ft` for RADIO RA/DH AGL).
  - Updated both PMDG 737 and PMDG 777 adapters to switch Captain & FO EFIS `MINS REF` selectors cleanly between **`BARO`** and **`RADIO`** (with `ROTOR_BRAKE` fallback on 777) and dial/read back `EFIS_BaroMinimums` vs `EFIS_RadioMinimums` independently, plus added automatic LVar slew polarity self-verification & faster coarse slew on PMDG 777 so dialing down to low minimums (e.g. `104 ft`) converges accurately without stalling.
  - Updated **Approach Minimums Callout (`"Minimum, landing."`)** to strictly compare **Radio Altitude (`RA`)** in `RADIO` mode (whether selected in the UI or physically flipped on the cockpit EFIS) vs **Indicated Barometric Altitude (`ALT`)** in `BARO` mode, and added `ROTOR_BRAKE` fallback to PMDG 777 After Landing `MINS RST`.

---

## [v0.3.0] — 2026-12-11
### Added
- **Asobo Cessna 172 Skyhawk Support (G1000 & Classic — MSFS 2020 & MSFS 2024):**
  - Automatic aircraft detection and dedicated pure SimConnect driver (no `Options.ini` setup required) with modular multi-aircraft telemetry architecture.
  - Separated **Preflight** and **Start Engine** flows (Avionics Bus 1 & 2, Fuel Selector BOTH, Aux Fuel Pump, Pitot Heat, Cabin PWR 12V, Takeoff Trim, exterior lights) plus **Auto-Taxi** with **180° Stand Swing-Out** (**Auto / Left / Right**) via the Interactive Taxi Planner.
  - **Auto Orbit Left / Right** at present position (standalone VFR or mid-circuit spacing with one-click resume) and Full-English neural voice support (**Alex** & **Sarah**).
- **Dedicated Auto Circuit Pattern Page & Engine (Cessna 172):**
  - Full VFR traffic pattern automation (Arm during taxi → auto-engage on runway Line-Up → Upwind → Crosswind → Downwind → Base → Final → smooth centerline landing) supporting **Low Pass**, **Touch & Go**, **Stop & Go**, **Full Stop**, and **Go Around** (manual UI button + automatic short-final safety guard).
  - Live top-down SVG traffic pattern visualizer, automatic current airport detection, Manual Circuit Altitude (**AGL / MSL**), Manual Circuit Speed (`65–115 kt`), live **Extend Upwind / Downwind**, **Turn Crosswind**, **Base for Final**, and instant pilot override.
  - Automatic aircraft-specific UI isolation: **Auto Circuit** is enabled exclusively for Cessna 172 and disabled for Boeing 737/777 (and vice versa).
- **Boeing FCOM Crew Role Presets, PM Verbal Commands & Bilingual Crew Flow Guide:**
  - Added one-click **Crew Role** presets directly on the Flight Deck: **I am PF (AI = PM)**, **I am PM (AI = PF)**, and **Full AI (PF + PM)**, plus automatic **Custom** detection while keeping every individual flow customizable in a reorganized Settings drawer.
  - Added **16 Pilot Flying verbal commands** (`Flaps`, `Gear Up/Down`, `Baro STD/QNH`, `10,000 ft`, `After Landing`, `Shutdown`) in **I am PM** mode so the AI PF calls out commands for you to execute as Pilot Monitoring.
  - Added an interactive in-app bilingual (**ID / EN**) **Crew Flow Guide** modal (and [CREW_FLOW_GUIDE.md](CREW_FLOW_GUIDE.md)) detailing PF vs PM responsibilities for Boeing 737 and Boeing 777.
- **PMDG Boeing 777 Electronic Checklist (ECL) Alignment & Upgraded Offline Voice Pack (1,699 Clips):**
  - Aligned all Boeing 777 (`77W` & `77F`) checklists 100% to the real **PMDG 777 Electronic Checklist (ECL)** sequence and removed leftover 737-only procedures (including `ADIRU ON`, `TAC ON`, and `GEAR UP` checklist handling).
  - Added native 777, C172, and PM verbal command callouts and upgraded English aviation acronym pronunciation (`QNH`, `IRS`, `ADIRU`, `APU`, `MCP`, `FMC`, `CDU`, `ILS`, `RTO`, `TA-RA`, `VREF`, `V1/VR/V2`, `LNAV/VNAV`, `TCAS`, `EFIS`, `EICAS`, `TO/GA`) across **Zan & Citra** (ElevenLabs `eleven_v4_turbo`) and **Alex & Sarah** (Microsoft Neural TTS).
- **Boeing 737 & 777 Cabin Signs (`NO PORTABLE DEVICES` vs `NO SMOKING`) Auto-Detection:**
  - Reads PMDG cockpit equipment LVars in real time (`L:NoSmokeNoElectronics` on 737, `L:NoSmokeElectronics` on 777) to distinguish modern **NO PORTABLE DEVICES** panels from classic **NO SMOKING** panels.
  - Automatically sets **NO PORTABLE DEVICES** `ON` on the ground, `OFF` climbing past 10,000 ft, and `ON` again descending below 10,000 ft — while keeping classic **NO SMOKING** switches continuously `ON` throughout the flight.
- **Boeing 737 & 777 Automated Flight Control Check:**
  - Smooth full-deflection **Elevator, Aileron & Rudder** check executed automatically after pushback comes to a stop and before the **Before Taxi Checklist** across all Boeing SOP presets (`738`, `77W`, `77F`).
- **Boeing 737 & 777 Airborne MCP Altitude Intervention (`ALT INTV` / Altitude Push):**
  - Automatically presses `ALT INTV` (PMDG 737) / Altitude Knob Push (PMDG 777) whenever the Copilot changes MCP Altitude in flight so VNAV climbs and descents execute immediately.
- **Boeing 737 & 777 After Landing EFIS Minimums Reset (`MINS RST`):**
  - Automatically resets/blanks Captain & FO EFIS BARO/RADIO Minimums displays during **After Landing Flow** across all Boeing SOP presets (`738`, `77W`, `77F`).
- **Developer Support / Donation Modal (Ko-fi + Indonesia QRIS):**
  - Added a **Support** button in the footer and **Settings → Support Development** with an offline **Ko-fi QR code** + direct checkout link (`https://ko-fi.com/mikhawardhana`) and a static **QRIS** tab for Indonesia payments.
- **Full English Flight Status UI:**
  - Standardized all live flight phase badges, status banners, Mini-HUD lines, and dialogs to clean aviation English (while keeping Indonesian/English offline FO voices).

### Fixed
- **Boeing 737 & 777 Pressurization Altitude (`FLT ALT` / `LAND ALT`):**
  - PMDG 737 now reliably sets Cruise (`FLT ALT`, 500 ft detents) and Landing (`LAND ALT`, 50 ft detents) altitudes from live FMC or SimBrief OFP during Preflight / Before Start with closed-loop readback verification (skipping bogus fallback values when no flight plan is loaded).
  - PMDG 777 now verifies both Outflow Valves `AUTO` and `LANDING ALT` knob pushed (`AUTO`) instead of attempting 737 manual dialing.
- **Boeing 737 & 777 TOD Descent Staging & Approach Flaps Schedule:**
  - Preserved automatic Stage 1 TOD MCP Altitude descent staging (`FL350 → FL130`) even if the **Descent** flow is triggered manually early during Cruise before reaching 12 NM to TOD.
  - Raised the Approach auto-flaps ceiling to `9,500 ft AGL` with weight-aware 777 maneuvering speeds so **Flaps 1** deploys reliably below UP speed, prevented premature Gear Down / Flaps 20 before Localizer capture, widened the Flaps 25 (`≤ 2,200 ft`) → Flaps 30 (`≤ 1,700 ft`) progression window, and added closed-loop PMDG 777 flap lever readback verification.
- **Auto-Taxi Route Computation & Stand Selection (`TaxiRoutePlanner` / `TaxiPlannerModal`):**
  - Fixed parking connector (`PathType == 3`) graph edges that could produce cross-runway shortcut routes, added curved Y-fork runway intersection branch detection, and allowed clicking & routing to any parking stand (including smaller/unlinked stands) on both the map and stand list.

---

## [v0.2.3] — 2026-12-10
### Added / Fixed
- **Boeing 737 & 777 Logo Light Full-Flight Lifecycle (`preflight` → `10,000 ft` → `parking stand`):**
  - Automatically turns **Logo Light ON** during **Preflight** and keeps it illuminated through Taxi, Takeoff, and Climb until passing **10,000 ft** (`climb_10k` turns Logo Light **OFF**).
  - Automatically turns **Logo Light ON** again when descending below **10,000 ft** (`descent_10k`), keeping it ON through Landing and Taxi-In until arriving at the **Parking Stand** (`shutdown` turns Logo Light **OFF**).
- **Boeing 737 & 777 After Landing Flight Directors OFF:**
  - Added `SET_MCP_FLIGHT_DIRECTORS` flow action in `FlowActionDispatcher` and added **Flight Directors (Captain & FO) OFF** to the `after_landing` flow across all Boeing SOP presets (`738`, `77W`, `77F`).

---

## [v0.2.2] — 2026-12-10
### Fixed
- **Automatic Background Updater (`HTTP 403` Rate-Limit Fix):**
  - Switched `AppUpdateService.CheckForUpdateAsync` to resolve the latest release directly through GitHub's zero-rate-limit Web Releases redirect (`/releases/latest` → `/releases/tag/<ver>`) and `/releases/expanded_assets/<ver>` endpoint as the primary path, eliminating `Update server returned HTTP 403.` errors caused by unauthenticated `api.github.com` 60 req/hr IP rate limits on shared ISP / CGNAT connections.
  - Preserved full SHA-256 checksum verification, lightweight App-Only Patch ZIP preference, `[FULL-UPDATE]` fallback detection, and automatic secondary fallback to the GitHub REST API with clear human-readable status messages.

---

## [v0.2.1] — 2026-12-09
### Added
- **Airborne MCP Heading Sync (`AutoSyncMcpHeading` — PMDG 737 & PMDG 777):**
  - Continuously keeps the MCP Heading bug (or Track bug when PMDG 777 MCP is in `TRK` mode) synchronized to the aircraft's live stabilized heading while airborne and tracking lateral navigation (`LNAV`, `VOR/LOC`, or `APP`).
  - Detects turns via live bank angle (`> 2.5°`) and yaw rate (`> 0.6°/s`), waits until wings are level and heading has stabilized for 2.2 seconds after every turn, and updates MCP HDG smoothly with a `±3°` anti-jitter deadband.
  - Immediately backs off whenever `HDG SEL` / `HDG HOLD` is active, below 450 ft AGL on departure, below 600 ft AGL on final approach, or during Takeoff / Smart Landing / Go-Around.
- **Comprehensive Crash-Safe Diagnostic Logging & Single-Instance Guard:**
  - Added global WPF/CLR exception hooks (`DispatcherUnhandledException`, `AppDomain.UnhandledException`, `TaskScheduler.UnobservedTaskException`) in `App.xaml.cs` with synchronous log flushing and dedicated `logs\crash_*.txt` dumps containing full exception chains plus live flight/MCP/PMDG/CDU telemetry snapshots.
  - Added single-instance mutex protection to prevent conflicting dual AVIONEX processes from sharing the same WebView2 profile and SimConnect stream.
  - Added millisecond timestamps (`HH:mm:ss.fff`), startup system header, decoded `SIMCONNECT_EXCEPTION` names with `SendID`/`Index`, `TelemetryUpdated` slow-frame `[PERF WARN]` watchdog, Facility Data timeout/error diagnostics, and clean shutdown log flushing.

### Fixed
- **MSFS 2020 Approach Freeze Eliminated (`TryResolveTargetRunway` & SimConnect Lock Decoupling):**
  - Cached SimBrief destination runway NavData lookups and moved GPS/OFP SQLite queries off the SimConnect receive thread so Approach telemetry above 25 NM from destination no longer triggers 60–120 Hz synchronous SQLite reads.
  - Decoupled `TelemetryUpdated` event dispatch from `_simConnectLock` on both `Pmdg777MsfsAdapter` and `Pmdg737MsfsAdapter` so cockpit switch commands and SimConnect receives can never starve each other.
- **PMDG 777 Duplicate SimConnect Event ID (`exception code: 9` / `AUTOPILOT_OFF`):**
  - Fixed duplicate `SimEventId` value `132` shared by `GearSet` and `AutopilotOff` (`AutopilotOff` now uses unique ID `133`), eliminating `SIMCONNECT_EXCEPTION_EVENT_ID_DUPLICATE` on connect and preventing `GEAR_SET(0)` from firing during 500 ft Smart Landing AP disconnect.
- **PMDG 777 & 737 EFIS BARO Minimums Exact Accuracy (Manual UI Value):**
  - Replaced fixed-duration LVar micro-pulses (which could oscillate and stop off-target, e.g., `303 ft` when `280 ft` was entered, or stop ±5 ft off) with a 3-stage precision dialer: coarse LVar slew down to `< 45 ft`, deterministic 1-ft SDK wheel / `ROTOR_BRAKE` / click stepping down to exact `±0–1 ft`, and adaptive binary-shrinking LVar fallback.
- **PMDG CDU Broadcast Diagnostics (`NEEDS SDK CONFIG`):**
  - Improved `CduPreflightProgrammer` error diagnostics to distinguish between genuinely Cold & Dark aircraft vs. powered aircraft missing `EnableCDUBroadcast.1=1` in `777_Options.ini` / `737_Options.ini`, and added a proactive startup/connect warning toast + detailed INI flag breakdown (`Data/CDU0/CDU1`).
- **Manual Phase Trigger Double-Run & UI Bridge Null-Safety:**
  - Prevented `TriggerFlowManuallyAsync` (e.g., clicking **Descent**) from running the same flow and checklist twice back-to-back, updated stale Smart Landing MCP ALT log wording, and added local adapter null-guards across async UI bridge handlers.

---

## [v0.2.0] — 2026-12-08
### Added
- **Automatic Background Self-Updater (App-Only Patch + Very Silent Install):**
  - Checks the dedicated public GitHub Releases repository (`mikebrew13/AVIONEX-Release`) silently on startup and on demand via **Settings → Check for Updates**.
  - Prefers lightweight **App-Only Patch ZIP** packages (~2–5 MB, keeping existing 1,566 offline voice MP3s, SimBrief config, and logs untouched) with full **SHA-256** integrity verification before staging.
  - Applies patches and full Inno Setup fallbacks (`/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS /RESTARTAPPLICATIONS`) completely silently in the background with automatic relaunch, plus an airborne safety guard preventing mid-flight restarts.
  - Updated `installer/build-installer.ps1` to generate both `AVIONEX-Setup-v<ver>.exe` and `AVIONEX-Patch-v<ver>.zip` along with `.sha256` checksum files.
- **Auto-Taxi Intermediate Runway Crossing Hold Short & Smooth Crossing Transitions:**
  - Eliminated acute hairpin/reversing spikes on runways during angled opposite-side taxiway crossings (e.g., WADD `S2 → Runway → N5`).
  - Added mandatory Hold Short stops with Parking Brake SET before crossing any active runway during Auto-Taxi (Departure & Arrival-to-Gate), paired with a **Cross RWY ✓** confirmation button in both the main dashboard and Interactive Taxi Planner.
- **Manual Taxi Automatic Detection:**
  - Automatically detects entering the departure runway during manual taxi-out (ignoring perpendicular mid-field crossings) to trigger **Before Takeoff / Line-Up Flow & Checklist**.
  - Automatically detects turning into a parking gate/stand during manual taxi-in (`AfterLanding`) to turn **Taxi Light OFF** for marshaller safety.

### Fixed
- **PMDG 737 Position Light (`STROBE & STEADY`):** Added closed-loop readback + self-adapting `ROTOR_BRAKE` (`12301/12302/12304`) verification so Position Light reliably switches to `STROBE & STEADY` on Line-Up.
- **PMDG 737 Landing Gear Lever (`OFF` Safety Guard):** Prevented premature Gear Lever movement to `OFF` before all landing gear are fully retracted (`AllGearUp == true`) and eliminated double-step overshoot during `Positive Rate → Gear UP`.
- **PMDG 737 & 777 EFIS BARO Minimums (Manual UI Sync):** Added automatic 350 ms debounced sync + window-blur flush for the UI `BARO Mins (ft)` field, removed false skip checks in `FlowActionDispatcher`, seeded PMDG 737 startup BARO values from `StartupPanelState`, and dialed both Captain & FO EFIS knobs + `MINS RST` accurately.
- **MCP Altitude Dialing:** Removed automatic MCP Altitude knob push / `ALT INTV` clicks when setting MCP Altitude on both PMDG 737 and PMDG 777.

---

## [v0.1.0] — 2026-12-06
### Fitur Awal
- Rebranding resmi **AVIONEX — Virtual FO** dengan logo & icon aplikasi khusus.
- Full-Auto Virtual First Officer untuk **PMDG 737-800NG** & **PMDG 777 (777-300ER / 777F / 777-200ER / 777-200LR)** dalam satu aplikasi di **MSFS 2024** dengan auto-detect pesawat saat Connect & SOP Garuda Indonesia terpisah (`garuda-indonesia-738.sop.yaml` & `garuda-indonesia-77w.sop.yaml`).
- **SimBrief OFP & Auto Right-CDU / MCP Preflight** lengkap untuk 737 & 777 (Uplink, Fuel/Payload, Discontinuity Cleanup, V-Speeds, THRUST LIM / N1 LIMIT).
- **Auto Engine Start** (737: 2 -> 1 motored start; 777: 2 -> 1 EEC Autostart dengan Packs tetap AUTO).
- **Auto Takeoff** (`TOGA -> Rotate -> CMD A / AP L`) untuk 737 & 777 menggunakan **sistem 3D centerline visual runway yang sama dengan Smart Landing** (PMDG NavData + MSFS 2024 SimConnect Facility Data `[SCENERY SYNC]`).
- **Smart Landing** (ILS & RNAV 500 ft takeover, flare halus dinamis & widebody B777-300ER tuning, rollout centerline hingga berhenti penuh) + **Automatic Go-Around** saat tidak stabil & **Captain Manual Go-Around Flow** (Flaps 15 pada 737 / Flaps 20 pada 777).
- **100% Offline Neural Voice** ElevenLabs v4 untuk **Zan (Male FO)** & **Citra (Female FO)** dengan pelafalan bahasa Inggris pada `QNH` dan klip penuh 737 & 777 (764 MP3 offline).
- Installer Windows bersih (`AVIONEX-Setup-v0.1.0.exe`).
