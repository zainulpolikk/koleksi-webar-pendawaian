# Project Status: Projek Mini - Lampu Tangga Suis Perantaraan & Soket Jejari

- **Course / Practical Work:** DEE10112 - Electrical Wiring (Mini Project, Politeknik Malaysia)
- **Domain Standard:** `electrical` (Suruhanjaya Tenaga / MS IEC 60364 & Electricity Regulations 1994 — overrides legacy Red/Black print diagrams on Pages 6 & 9; strictly **Brown** Live/Strappers/Switch Wire, **Blue** Neutral, **Green/Yellow** Earth; Litar 1 Lampu Tangga 1.5mm² via **RCCB 60A 100mA + MCB 6A + Bar N1**; Litar 2 Soket Jejari `SAK1 & SAK2` 2.5mm² via **RCCB 60A 30mA + MCB 20A + Bar N2**)
- **Project Folder:** `C:\Users\zainul\Desktop\ProjekWebAR\mini-project-intermediate-ar`
- **Primary Language:** Bahasa Melayu

## (a) Master Checklist

- [x] Create `mini-project-intermediate-ar/` folder and copy source PDF (`assets/PW_MINI_PROJEK_DET10112.pdf`)
- [x] Initialize `PROJECT_STATUS.md` with Master Checklist
- [x] **Milestone 1.1:** Crop clean Page 6 Section 4.0 Layout Diagram (`target_preview.png` & `mini-project-layout-marker.png`, 1460x1066, aspect 0.730) and inspect quality
- [x] **Milestone 1.2:** Compile MindAR marker (`target.mind`, 699.7 KB) via `compile_target.mjs`
- [x] **Milestone 2.0:** Finalize Stage 2 architecture (reusing PW5 boilerplate: dark matte slate preview floor `#1e293b`, `0.35` semi-transparent marker plane, spaced parallel wires with 2.5mm² vs 1.5mm² gauge differentiation, full X-Ray conduits + DB + `S1/S3` 2-Way Switches + `S2` Intermediate Switch with `L1/L2/L3/L4` parallel/cross-over mechanism + Batten Lamp + `SAK1 & SAK2`)
- [x] **Milestone 3.1:** Build 3D Mini Project Hardware (`Y >= 0`) aligned to Page 6 Section 4.0 Layout Diagram
- [x] **Milestone 3.2:** Implement 4 Bahasa Melayu HUD Modes + `"X-Ray Konduit & Aksesori"` + `"Papar / Sembunyi Nama Suis"` + 3-Switch Staircase Control (`Tekan S1/S2/S3`) + `"Uji Soket SAK1 & SAK2"` + Task 9.0 Multimeter Tests + Tap-to-Inspect
- [x] **Milestone 3.3:** Run headless GPU verification (`verify_ar.mjs` -> `minY >= 0`, zero JS errors) + inspect `sheet_a.jpg`
- [x] **Milestone 3.4:** Verify GitHub Pages portability & `serve.py` HTTPS readiness and finalize `PROJECT_STATUS.md` and `WORKSPACE_STATUS.md`

## (b) Key Architectural Decisions & File Paths

- **Entry App:** `C:\Users\zainul\Desktop\ProjekWebAR\mini-project-intermediate-ar\index.html` (relative paths `./target.mind`, `./target_preview.png` for GitHub Pages)
- **Target Marker:** `C:\Users\zainul\Desktop\ProjekWebAR\mini-project-intermediate-ar\target_preview.png` (`mini-project-layout-marker.png`, `1460x1066`, aspect `0.730`) -> `target.mind` (`699.7 KB`)
- **Visual Upgrades:** Dark matte slate floor `#1e293b` + `opacity: 0.35` marker reference plane in preview (hidden in live AR); `4mm-6mm` spaced parallel wires (`2.5mm²` thicker Socket Radial vs `1.5mm²` Lighting); full X-Ray housings including animated **Intermediate Switch `S2` (`L1/L2/L3/L4` Parallel vs. Cross-Over contacts)**, `S1 & S3` (`C/L1/L2`), Batten Lamp (`L/N/E`), and `SAK1/SAK2` (`L/N/E`).
- **Coordinate Rule:** All 3D geometry strictly `Y >= 0` above marker plane `y = 0`.
- **Verification Audit (`build/audit.json`):** `minY = 0`, `maxY = 0.082`, `yAboveMarker = true`, `223` meshes, `26,494` triangles, `4` wiring steps, `8` hotspots, `0` console/JS errors.
- **Verification Sheet:** `C:\Users\zainul\Desktop\ProjekWebAR\mini-project-intermediate-ar\build\sheet_a.jpg`

## (c) Current Active Step

**Completed / Ready for Smartphone Testing & GitHub Pages Deployment**

## (d) Exact Next Action

1. Test locally on smartphone over HTTPS: `python webar-edu-builder\scripts\serve.py mini-project-intermediate-ar`
2. Scan Page 6 Section 4.0 of `PW MINI PROJEK DET10112.pdf` (or `target_preview.png` / `mini-project-layout-marker.png`).
3. To deploy to GitHub Pages, publish `index.html`, `target.mind`, and `target_preview.png` from `mini-project-intermediate-ar/`.
