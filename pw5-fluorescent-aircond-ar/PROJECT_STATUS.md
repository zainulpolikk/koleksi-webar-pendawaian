# Project Status: PW5 - Lampu Pendaflour & Soket 15A Aircond

- **Course / Practical Work:** DEE10112 - Electrical Wiring (PW5, Politeknik Malaysia)
- **Domain Standard:** `electrical` (Suruhanjaya Tenaga / MS IEC 60364 & Electricity Regulations 1994 — Litar 1 Aircond 15A: 2.5mm² Brown/Blue/Green-Yellow via **RCCB 60A 30mA + MCB 20A + Bar N2 + Double Pole Switch**; Litar 2 Lampu Pendaflour: 1.5mm² Brown/Blue/Green-Yellow via **RCCB 60A 100mA + MCB 6A + Bar N1 + 1-Way Switch**)
- **Project Folder:** `C:\Users\zainul\Desktop\ProjekWebAR\pw5-fluorescent-aircond-ar`
- **Primary Language:** Bahasa Melayu

## (a) Master Checklist

- [x] Create `pw5-fluorescent-aircond-ar/` folder and copy source PDF (`assets/PW5_DET10112.pdf`)
- [x] Initialize `PROJECT_STATUS.md` with Master Checklist
- [x] **Milestone 1.1:** Crop clean Page 3 Section 5.0 Layout Diagram (`target_preview.png` & `pw5-layout-marker.png`, 1458x1042, aspect 0.715) and inspect quality
- [x] **Milestone 1.2:** Compile MindAR marker (`target.mind`, 596.8 KB) via `compile_target.mjs`
- [x] **Milestone 2.0:** Finalize Stage 2 architecture (reusing PW4 boilerplate: dark matte slate preview floor `#1e293b`, `0.35` semi-transparent marker plane, spaced parallel wires with 2.5mm² vs 1.5mm² gauge differentiation, full X-Ray conduits + DB + DP Switch + 1-Way Switch + Fluorescent Lamp + 15A Socket)
- [x] **Milestone 3.1:** Build 3D PW5 Hardware (`Y >= 0`): DB 12-Way (center), Tee-box (`15cm`), 3-way boxes (`20cm`), `90° Aras Siling` bends (`15cm` up to Fluorescent Lamp, `15cm` right to 15A Socket), `21cm` 45° offsets to 1-Way Switch & DP Switch, 2.5mm² vs 1.5mm² cables, X-Ray housings with `L1/N1/L2/N1` dual DP contacts, `C/L` 1-way contact, Fluorescent choke/starter + `N/E/L`, 15A Socket `E/N/L`, Multimeter/Insulation Tester, and 3D Dimension Callouts
- [x] **Milestone 3.2:** Implement 4 Bahasa Melayu HUD Modes + `"X-Ray Konduit & Aksesori"` + Circuit 1/2 filters + Live Lamp Starter Flash & Simultaneous DP Switch Test + Task 9.0 Tests (Fluorescent & Aircond Continuity, Polarity, Insulation) + Tap-to-Inspect
- [x] **Milestone 3.3:** Run headless GPU verification (`verify_ar.mjs` -> `minY >= 0`, zero JS errors) + inspect `sheet_a.jpg`
- [x] **Milestone 3.4:** Verify GitHub Pages portability & `serve.py` HTTPS readiness and finalize `PROJECT_STATUS.md` and `WORKSPACE_STATUS.md`

## (b) Key Architectural Decisions & File Paths

- **Entry App:** `C:\Users\zainul\Desktop\ProjekWebAR\pw5-fluorescent-aircond-ar\index.html` (relative paths `./target.mind`, `./target_preview.png` for GitHub Pages)
- **Target Marker:** `C:\Users\zainul\Desktop\ProjekWebAR\pw5-fluorescent-aircond-ar\target_preview.png` (and `pw5-layout-marker.png`, `1458x1042`, aspect `0.715`) -> `target.mind` (`596.8 KB`)
- **Visual Upgrades:** Dark matte slate floor `#1e293b` + `opacity: 0.35` marker reference plane in preview (hidden in live AR); `4mm-6mm` spaced parallel wires with distinct `2.5mm²` (Aircond) vs `1.5mm²` (Fluorescent) 3D cable gauges; full X-Ray glass housings on conduits, DB cover, DP Switch (`L1/N1/L2/N1` dual contacts), 1-Way Switch (`C/L`), Fluorescent Lamp (`N/E/L` + choke + starter), and 15A Socket (`E/N/L`).
- **Coordinate Rule:** All 3D geometry strictly `Y >= 0` above marker plane `y = 0`.
- **Verification Audit (`build/audit.json`):** `minY = 0`, `maxY = 0.082`, `yAboveMarker = true`, `173` meshes, `20,112` triangles, `4` wiring steps, `6` hotspots, `0` console/JS errors.
- **Verification Sheet:** `C:\Users\zainul\Desktop\ProjekWebAR\pw5-fluorescent-aircond-ar\build\sheet_a.jpg`

## (c) Current Active Step

**Completed / Ready for Smartphone Testing & GitHub Pages Deployment**

## (d) Exact Next Action

1. Test locally on smartphone over HTTPS: `python webar-edu-builder\scripts\serve.py pw5-fluorescent-aircond-ar`
2. Scan Page 3 Section 5.0 of `PW5 DET10112` (or `target_preview.png` / `pw5-layout-marker.png`).
3. To deploy to GitHub Pages, publish `index.html`, `target.mind`, and `target_preview.png` from `pw5-fluorescent-aircond-ar/`.
