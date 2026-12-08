# IndoCopilot 737 — Full-Auto Virtual FO (PMDG 737 | MSFS 2024 & 2020)

Aplikasi Copilot Otomatis (Pilot Monitoring / First Officer) super ringan berbasis **.NET 8 + WPF** untuk pesawat **PMDG 737 Series** di **MSFS 2024 (Microsoft Store & Steam)** dengan arsitektur driver modular yang siap mendukung **MSFS 2020** dan kustomisasi **SOP Maskapai Indonesia**.

## Fitur Utama
- **Super Ringan**: Pure .NET 8 + WPF tanpa Electron/Chromium (RAM ~30–55 MB, CPU < 1% saat terbang).
- **Full-Auto Minim Intervensi**: Transisi fase otomatis dari *Preflight* s/d *Shutdown* berdasarkan aksi alami Captain (PF), telemetri SimConnect, dan data **FMC PMDG 737** (`V1`, `VR`, `V2`, `Takeoff/Landing Flaps`, `Cruise FL`, `TA/TL`).
- **Profil SOP Gaya Garuda Indonesia (B737-800NG)** (`presets/sop/garuda-indonesia-738.sop.yaml`):
  - Regulasi Indonesia: **Transition Altitude 11.000 ft**, **Transition Level FL130**, **QNH hPa**, **NADP 2** (1.000 ft AGL).
  - Auto-Gear Up/Down, Auto-Flaps Retract/Extend, Auto-Speedbrake Arm, Auto-STD/QNH Baro Sync, Stabilized Approach Monitor (1.000 ft / 500 ft AGL), Auto-APU Start setelah mendarat.
  - **Cabin Crew PA dwibahasa (Indonesia & Inggris)**.
- **SimBrief + PMDG EFB → Auto Isi Full CDU Preflight**: Tarik OFP terbaru dari SimBrief lalu biarkan Copilot mengetik penuh di CDU Boeing 737 sesuai alur PMDG + EFB: `POS INIT` + IRS GPS, `RTE` (prioritas **PMDG Native `REQUEST -> LOAD`** dengan fallback manual SimBrief otomatis), `DEP` (Runway + SID), `ARR` (STAR + ILS/RNV), **Auto-Cleanup `ROUTE DISCONTINUITY`** di halaman `LEGS`, `PERF INIT` (**`REQUEST -> LOAD`** + override **TA 11.000 ft**), `N1 LIMIT` (Assumed Temp `SEL/OAT` + Derate `TO/TO-1/TO-2`), `TAKEOFF REF` (Flaps/CG/Trim/V1/VR/V2), serta sinkronisasi Pressurization Overhead.
- **Auto Start Engine (Eng 2 → Eng 1)**: Copilot otomatis menyalakan Engine 2 lalu Engine 1 (`GRD` → pantau N2 25% → Fuel Control Lever `IDLE` → pantau Starter Cutout ≥ 56% N2), lalu otomatis lanjut ke *After Start Flow*.
- **Mini HUD Overlay**: Bar mini transparan *Always-On-Top* yang bisa diparkir di pojok layar MSFS 2024.
- **Kecepatan Flow & Proteksi Sakelar**: Delay antar langkah (`Delay Flow (ms)`) dapat diatur langsung dari UI, dan setiap sakelar dicek posisinya terlebih dahulu (`[SKIP - Sudah sesuai]`) agar tombol yang sudah menyala tidak pernah dimatikan lagi.
- **Auto-Configurator `737_Options.ini`**: Memeriksa dan mengaktifkan `[SDK] EnableDataBroadcast=1` & `EnableCDUBroadcast.0=1` otomatis.

## Cara Menjalankan
1. Build atau jalankan aplikasi:
   ```powershell
   dotnet run --project src\Copilot.App\Copilot.App.csproj -c Release
   ```
   Atau langsung buka hasil build di `src\Copilot.App\bin\x64\Release\net8.0-windows\IndoCopilot737.exe`.
2. Klik **Connect MSFS 2024** saat PMDG 737 sudah dimuat di MSFS 2024 (atau klik **Sandbox Mode** untuk mencoba tanpa membuka MSFS).
3. Untuk menyesuaikan SOP maskapai Indonesia lain, salin dan ubah file YAML di folder `presets\sop\`.

## Pengujian Otomatis
```powershell
dotnet test Copilot.sln -c Release
```
