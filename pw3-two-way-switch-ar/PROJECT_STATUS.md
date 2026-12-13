# Project Status: PW3 - Suis Dua Hala (Two-Way Switch Controlling 2 Batten Lamps)

- **Course / Practical Work:** DEE10112 - Electrical Wiring (PW3, Politeknik Malaysia)
- **Domain Standard:** `electrical` (Suruhanjaya Tenaga / MS IEC 60364 & Electricity Regulations 1994 — strictly 1.5mm² **Brown** Live/Strappers/Switch Wire, **Blue** Neutral, **Green/Yellow** Earth; overrides Page 6 legacy print note)
- **Project Folder:** `C:\Users\zainul\Desktop\ProjekWebAR\pw3-two-way-switch-ar`
- **Primary Language:** Bahasa Melayu

## (a) Master Checklist

- [x] Create `pw3-two-way-switch-ar/` folder and copy source PDF (`assets/PW3_DET10112.pdf`)
- [x] Initialize `PROJECT_STATUS.md` with Master Checklist
- [x] **Milestone 1.1:** Crop clean Page 3 Section 5.0 Layout Diagram (`target_preview.png` & `pw3-layout-marker.png`, 1452x938, aspect 0.646) and inspect quality
- [x] **Milestone 1.2:** Compile MindAR marker (`target.mind`, 552.1 KB) via `compile_target.mjs`
- [x] **Milestone 2.0:** Finalize Stage 2 architecture (reusing PW2 boilerplate + PW3 upgrades: dark matte slate preview floor `#1e293b`, `0.35` semi-transparent marker plane, spaced parallel wires, full X-Ray for conduits + S1/S2 (`C/L1/L2` + moving rocker contact) + Lamp 1/2 (`L/N/E` parallel looping))
- [x] **Milestone 3.1:** Build 3D PW3 Hardware (`Y >= 0`): DB 12-Way (right), two 3-way boxes (`10cm` spacing), 90° ceiling bends to Batten Lamp 1 & 2, 45° offsets (`21cm`) to S1 & S2, spaced parallel Brown/Blue/Green-Yellow cables, S1/S2 internal `C/L1/L2` brass terminals & moving contact bars, Lamp 1 & 2 internal `L/N/E` brass terminals, Multimeter/Insulation Tester, and toggleable 3D Dimension Callouts
- [x] **Milestone 3.2:** Implement 4 Bahasa Melayu HUD Modes + `"X-Ray Konduit & Aksesori"` + Live Two-Way Switch Test (`Tekan Suis S1` / `Tekan Suis S2`) + Task 9.0 Tests + Tap-to-Inspect
- [x] **Milestone 3.3:** Run headless GPU verification (`verify_ar.mjs` -> `minY >= 0`, zero JS errors) + inspect `sheet_*.jpg`
- [x] **Milestone 3.4:** Verify GitHub Pages portability & `serve.py` HTTPS readiness and finalize `PROJECT_STATUS.md`

## (b) Key Architectural Decisions & File Paths

- **Entry App:** `C:\Users\zainul\Desktop\ProjekWebAR\pw3-two-way-switch-ar\index.html` (relative paths `./target.mind`, `./target_preview.png` for GitHub Pages)
- **Target Marker:** `C:\Users\zainul\Desktop\ProjekWebAR\pw3-two-way-switch-ar\target_preview.png` (and `pw3-layout-marker.png`, `1452x938`, aspect `0.646`) -> `target.mind` (`552.1 KB`)
- **Visual Upgrades:** Dark matte slate floor `#1e293b` + `opacity: 0.35` marker reference plane in preview (hidden in live AR); `4mm-6mm` spaced parallel wires inside 20mm white PVC pipes; full X-Ray glass housings on conduits, S1/S2, and Lamp 1/2.
- **Coordinate Rule:** All 3D geometry strictly `Y >= 0` above marker plane `y = 0`.

- **Verification Audit (`build/audit.json`):** `minY = 0`, `maxY = 0.091`, `yAboveMarker = true`, `130` meshes, `14,910` triangles, `4` wiring steps, `6` hotspots, `0` console/JS errors.
- **Verification Sheet:** `C:\Users\zainul\Desktop\ProjekWebAR\pw3-two-way-switch-ar\build\sheet_a.jpg`
- **GitHub Pages Ready:** Verified relative paths (`./target_preview.png`, `./target.mind`) in `index.html`.

## (c) Current Active Step

**Completed / Ready for Smartphone Testing & GitHub Pages Deployment**

## (d) Exact Next Action

1. Test locally on smartphone over HTTPS: `python webar-edu-builder\scripts\serve.py pw3-two-way-switch-ar`
2. Scan Page 3 Section 5.0 of `PW3 DET10112` (or `target_preview.png` / `pw3-layout-marker.png`).
3. To deploy to GitHub Pages, publish `index.html`, `target.mind`, and `target_preview.png` from `pw3-two-way-switch-ar/`.
