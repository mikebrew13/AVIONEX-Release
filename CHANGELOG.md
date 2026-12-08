# Changelog — AVIONEX Virtual FO

Format versi mengikuti **Semantic Versioning (`vMAJOR.MINOR.PATCH`)**:
- **PATCH (`v0.1.1`)**: Perbaikan bug, tuning landing/flare/centerline, atau koreksi voice kecil.
- **MINOR (`v0.2.0`)**: Penambahan fitur baru (misalnya SOP baru, mode pesawat baru, callout/flow baru).
- **MAJOR (`v1.0.0`)**: Rilis stabil penuh atau perubahan arsitektur besar.

Untuk menaikkan versi di masa depan, cukup ubah `<VersionPrefix>` di [Directory.Build.props](Directory.Build.props) — versi pada `AVIONEX.exe`, seluruh DLL, UI aplikasi, dan nama file installer akan ikut berubah otomatis.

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
