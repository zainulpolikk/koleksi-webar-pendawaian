# Project Status: PW2 - Pendawaian Domestik: Lampu & Kipas Siling

- **Course / Practical Work:** DEE10112 - Electrical Wiring (PW2, Politeknik Malaysia)
- **Domain Standard:** `electrical` (Suruhanjaya Tenaga / MS IEC 60364 & Electricity Regulations 1994 — strictly 1.5mm² **Brown** Live/Switch, **Blue** Neutral, **Green/Yellow** Earth; overrides Page 6 legacy print note)
- **Project Folder:** `C:\Users\zainul\Desktop\ProjekWebAR\pw2-light-fan-ar`
- **Primary Language:** Bahasa Melayu

## (a) Master Checklist

- [x] Create `pw2-light-fan-ar/` folder and copy source PDF (`assets/PW2_DET10112.pdf`)
- [x] Initialize `PROJECT_STATUS.md` with step-by-step Master Checklist
- [x] **Milestone 1.1:** Crop clean Page 3 Section 5.0 Layout Diagram (`target_preview.png` & `pw2-layout-marker.png`, 1460x1063, aspect 0.728) and inspect quality
- [x] **Milestone 1.2:** Compile MindAR marker (`target.mind`, 628.2 KB) via `compile_target.mjs`
- [x] **Milestone 2.0:** Finalize Stage 2 architecture (reusing PW1 boilerplate, 4 HUD modes, 3D conduit + dimensions, X-Ray Conduit, Live Switch/Regulator Test, Task 9.0 Tests, Tap-to-Inspect)
- [x] **Milestone 3.1:** Build 3D PW2 Hardware over marker (`Y >= 0`): DB 12-Way (`Main Switch`, `RCCB 100mA`, `RCCB 30mA`, `MCB 6A #1`, `MCB 6A #2`, `N1`, `G`), 20mm white PVC conduits + 3-way boxes + male-female connectors + 90° ceiling bends + 45° offsets (`21cm`), 1.5mm² Brown/Blue/Green-Yellow internal wires, Batten Lamp, Ceiling Fan (3 rotating blades), 1-Way Switch 1 & 2, Fan Regulator (0–5 dial), Multimeter/Insulation Tester, and toggleable 3D Dimension Callouts
- [x] **Milestone 3.2:** Implement 4 Bahasa Melayu HUD Modes + X-Ray Konduit + Tap-to-Inspect Info Cards in `index.html`
- [x] **Milestone 3.3:** Run headless GPU verification (`verify_ar.mjs` -> `minY >= 0`, zero JS errors) + inspect `sheet_*.jpg`
- [x] **Milestone 3.4:** Verify GitHub Pages portability (relative paths) + `serve.py` HTTPS readiness and finalize `PROJECT_STATUS.md`

## (b) Key Architectural Decisions & File Paths

- **Boilerplate Base:** Reusing proven MindAR `1.2.5` + Three.js `0.160.0` structure, mobile glassmorphic HUD CSS, raycasting, and preview/verification hooks from `pw1-distribution-board-ar/index.html`.
- **Entry App:** `C:\Users\zainul\Desktop\ProjekWebAR\pw2-light-fan-ar\index.html` (100% relative paths `./target.mind`, `./target_preview.png` for GitHub Pages deployment)
- **Target Marker:** `C:\Users\zainul\Desktop\ProjekWebAR\pw2-light-fan-ar\target_preview.png` (also copied to `pw2-layout-marker.png`, 1460x1063, aspect `0.728`) -> `target.mind` (`628.2 KB`)
- **Coordinate Rule:** All 3D geometry strictly `Y >= 0` above marker plane `y = 0`.

- **Verification Audit (`build/audit.json`):** `minY = 0`, `maxY = 0.106`, `yAboveMarker = true`, `84` meshes, `17,838` triangles, `2` circuit steps, `8` hotspots, `0` console/JS errors.
- **Verification Sheets:** `build/sheet_a.jpg`, `build/sheet_b.jpg`
- **GitHub Pages Ready:** Confirmed strictly relative asset paths (`./target_preview.png`, `./target.mind`) in `index.html`.

## (c) Current Active Step

**Completed / Ready for Smartphone Testing & GitHub Pages Deployment**

## (d) Exact Next Action

1. Test locally on smartphone over HTTPS: `python webar-edu-builder\scripts\serve.py pw2-light-fan-ar`
2. Scan Page 3 Section 5.0 of `PW2 DET10112` (or `target_preview.png` / `pw2-layout-marker.png`).
3. To deploy to GitHub Pages, upload `index.html`, `target.mind`, and `target_preview.png` from `pw2-light-fan-ar/`.
