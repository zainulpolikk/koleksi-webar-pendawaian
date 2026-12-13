# Project Status: PW1 - Papan Agihan Satu Fasa (Single-Phase Distribution Board)

- **Course / Practical Work:** DEE10112 - Electrical Wiring (PW1, Politeknik Malaysia)
- **Domain Standard:** `electrical` (Suruhanjaya Tenaga / MS IEC 60364, Brown = Live, Blue = Neutral, Green/Yellow = Earth)
- **Project Folder:** `C:\Users\zainul\Desktop\ProjekWebAR\pw1-distribution-board-ar`
- **Primary Language:** Bahasa Melayu (retaining standard Malaysian technical terms: Main Switch, RCCB, MCB, Neutral Link, Earth Bar)

## (a) Master Checklist

- [x] Create `pw1-distribution-board-ar/` project folder and copy source PDF (`assets/PW1_DET10112.pdf`)
- [x] Initialize `PROJECT_STATUS.md` with detailed Master Plan & Checklist
- [x] **Milestone 1.1:** Crop clean Page 3 Section 5.0 Layout Diagram (`target_preview.png`, 995x565, aspect 0.568) and inspect quality
- [x] **Milestone 1.2:** Compile AR image marker (`target.mind`, 581.2 KB) via MindAR Compiler (`compile_target.mjs`)
- [x] **Milestone 2.0:** Finalize Stage 2 Design Plan (6 Wiring Steps, Tap-to-Inspect Hotspots + Task 7.0/8.0 Schematic Symbols, Fault Simulations, X-Ray DB Cover)
- [x] **Milestone 3.1:** Build 3D Distribution Board & Upstream Supply (`Service Fuse`, `Neutral Link`, `Meter kWh`, `Main Switch 63A`, parallel `RCCB 63A 100mA` & `RCCB 63A 30mA`, `MCB` bank `6A/6A/20A/20A/32A`, isolated `N1` & `N2` bars, `Earth Bar G`, `Earth Rod`, `Multimeter`, and `DB Cover + DIN Shroud`) at `Y >= 0`
- [x] **Milestone 3.2:** Implement Bahasa Melayu HUD + 6-Step Task 9.1 Wiring Mode with animated `FlowPulse` current paths + 3D Pointer
- [x] **Milestone 3.3:** Implement Tap-to-Inspect Cards (Name, Rating, Task 7.0 Protection Function, and rendered 2D Schematic Symbol SVG for Task 8.0)
- [x] **Milestone 3.4:** Implement Fault Simulation Mode (`Uji Butang Test RCCB` + `Simulasi Ralat: Neutral Bercampur N1 + N2` with red arc + RCCB trip) & X-Ray / Buka Penutup DB toggle
- [x] **Milestone 3.5:** Run headless verification (`verify_ar.mjs` -> `minY >= 0`, zero errors) + inspect `sheet_*.jpg` across multiple angles/modes
- [x] **Milestone 3.6:** Verify `serve.py` HTTPS mobile launch readiness and finalize `PROJECT_STATUS.md`

## (b) Key Architectural Decisions & File Paths

- **Entry App:** `C:\Users\zainul\Desktop\ProjekWebAR\pw1-distribution-board-ar\index.html`
- **Source PDF:** `C:\Users\zainul\Desktop\ProjekWebAR\pw1-distribution-board-ar\assets\PW1_DET10112.pdf`
- **Target Diagram:** `C:\Users\zainul\Desktop\ProjekWebAR\pw1-distribution-board-ar\target_preview.png` (`995x565`, Page 3 Section 5.0 black-and-white Layout Diagram, aspect `0.568`)
- **Compiled Target:** `C:\Users\zainul\Desktop\ProjekWebAR\pw1-distribution-board-ar\target.mind` (`581.2 KB`)
- **Stage 2 Design Plan:**
  - **6 Steps (Task 9.1):** (1) SESB Incoming 10mm² -> Service Fuse 63A & Neutral Link -> Meter kWh -> Main Switch 63A; (2) Parallel split from Main Switch to BOTH RCCB 63A 100mA & RCCB 63A 30mA (MS IEC 60364); (3) RCCB 100mA -> 6A MCBs (Lampu) & N1; (4) RCCB 30mA -> 20A/32A MCBs (Soket) & N2; (5) Earth Bar G -> Earth Rod (Green/Yellow); (6) Final Inspection & Continuity Check (Multimeter).
  - **Hotspots (Task 7.0 + Task 8.0 SVG Symbol):** `sesb_supply`, `service_fuse`, `meter_kwh`, `main_switch`, `rccb_100`, `rccb_30`, `mcb_lamp`, `mcb_socket`, `neutral_n1`, `neutral_n2`, `earth_system`, `db_cover`.
  - **Fault Simulations:** (a) `Uji Butang Test RCCB` (virtual test press & trip); (b) `Neutral Bercampur (N1 + N2)` (red fault arc between N1 & N2 + immediate RCCB trip).
  - **X-Ray / Buka Penutup DB:** Translucent lift/open of DB front door & DIN rail shroud.
- **Coordinate Rule:** All 3D geometry strictly `Y >= 0` above marker plane `y = 0`.

- **Verification Audit (`build/audit.json`):** `minY = 0`, `maxY = 0.15259`, `yAboveMarker = true`, `196` meshes, `27,756` triangles, `6` steps, `12` hotspots, `0` console/page errors.
- **Verification Sheet:** `C:\Users\zainul\Desktop\ProjekWebAR\pw1-distribution-board-ar\build\sheet_a.jpg`
- **HTTPS Mobile Server:** `serve.py` TLS cert generation verified (`build/cert.pem`, `build/key.pem`) for LAN IP `192.168.0.108:8443`.

## (c) Current Active Step

**Completed / Ready for Smartphone Testing**

## (d) Exact Next Action

1. Print or display Page 3 Section 5.0 Layout Diagram (`target_preview.png`).
2. Start the mobile HTTPS server: `python webar-edu-builder\scripts\serve.py pw1-distribution-board-ar`
3. Open `https://<LAN-IP>:8443/` on Android Chrome or iOS Safari, accept the local self-signed cert once, and scan the printed PW1 diagram.
