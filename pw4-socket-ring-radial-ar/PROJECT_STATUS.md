# Project Status: PW4 - Soket 13A Litar Radial & Gelang (Ring)

- **Course / Practical Work:** DEE10112 - Electrical Wiring (PW4, Politeknik Malaysia)
- **Domain Standard:** `electrical` (Suruhanjaya Tenaga / MS IEC 60364 & Electricity Regulations 1994 — strictly 2.5mm² **Brown** Live, **Blue** Neutral, **Green/Yellow** Earth; RCCB 60A 30mA + MCB 20A Radial & Ring + Isolated Neutral Bar N2 + Earth Bar G)
- **Project Folder:** `C:\Users\zainul\Desktop\ProjekWebAR\pw4-socket-ring-radial-ar`
- **Primary Language:** Bahasa Melayu

## (a) Master Checklist

- [x] Create `pw4-socket-ring-radial-ar/` folder and copy source PDF (`assets/PW4_DET10112.pdf`)
- [x] Initialize `PROJECT_STATUS.md` with Master Checklist
- [x] **Milestone 1.1:** Crop clean Page 3 Section 5.0 Layout Diagram (`target_preview.png` & `pw4-layout-marker.png`, 1448x862, aspect 0.595) and inspect quality
- [x] **Milestone 1.2:** Compile MindAR marker (`target.mind`, 530.9 KB) via `compile_target.mjs`
- [x] **Milestone 2.0:** Finalize Stage 2 architecture (reusing PW3 boilerplate: dark matte slate preview floor `#1e293b`, `0.35` semi-transparent marker plane, spaced parallel 2.5mm² cables incl. 2x3 6-wire Ring bundle, full X-Ray conduits + DB + Soket 1–4 internal `L/N/E` brass terminals)
- [x] **Milestone 3.1:** Build 3D PW4 Hardware (`Y >= 0`): DB 12-Way (center), top Tee-box (`15cm`), left & right 3-way boxes (`20cm`), `15cm` vertical drops, `21cm` 45° offsets, `20cm` drops, `Soket 1 & 2` (Radial: 1 cable set at Soket 2), `Soket 3 & 4` (Ring: 2 looped cable sets at both Soket 3 & 4), 2-row x 3-wire parallel Ring bundle on right conduit, X-Ray housings, 3-Pin 13A Socket Tester, Multimeter/Insulation Tester, and toggleable 3D Dimension Callouts
- [x] **Milestone 3.2:** Implement 4 Bahasa Melayu HUD Modes + `"X-Ray Konduit & Aksesori"` + Circuit 1 (Radial) / Circuit 2 (Ring) filters + Live 13A Socket Tester (`Soket 1–4`) & `"Uji Trip RCCB 30mA"` + Task 9.0 Tests (Ring End-to-End Continuity, Radial/Ring Polarity & Continuity, Insulation) + Tap-to-Inspect
- [x] **Milestone 3.3:** Run headless GPU verification (`verify_ar.mjs` -> `minY >= 0`, zero JS errors) + inspect `sheet_a.jpg`
- [x] **Milestone 3.4:** Verify GitHub Pages portability & `serve.py` HTTPS readiness and finalize `PROJECT_STATUS.md` and `WORKSPACE_STATUS.md`

## (b) Key Architectural Decisions & File Paths

- **Entry App:** `C:\Users\zainul\Desktop\ProjekWebAR\pw4-socket-ring-radial-ar\index.html` (relative paths `./target.mind`, `./target_preview.png` for GitHub Pages)
- **Target Marker:** `C:\Users\zainul\Desktop\ProjekWebAR\pw4-socket-ring-radial-ar\target_preview.png` (and `pw4-layout-marker.png`, `1448x862`, aspect `0.595`) -> `target.mind` (`530.9 KB`)
- **Visual Upgrades:** Dark matte slate floor `#1e293b` + `opacity: 0.35` marker reference plane in preview (hidden in live AR); `4mm-6mm` spaced parallel 2.5mm² cables inside 20mm white PVC pipes (including 2-row × 3-wire 6-conductor bundle on right Ring branch); full X-Ray glass housings on conduits, DB cover, and Soket 1–4 (`L, N, E` brass terminals).
- **Coordinate Rule:** All 3D geometry strictly `Y >= 0` above marker plane `y = 0`.
- **Verification Audit (`build/audit.json`):** `minY = 0`, `maxY = 0.0676`, `yAboveMarker = true`, `197` meshes, `21,222` triangles, `4` wiring steps, `6` hotspots, `0` console/JS errors.
- **Verification Sheet:** `C:\Users\zainul\Desktop\ProjekWebAR\pw4-socket-ring-radial-ar\build\sheet_a.jpg`

## (c) Current Active Step

**Completed / Ready for Smartphone Testing & GitHub Pages Deployment**

## (d) Exact Next Action

1. Test locally on smartphone over HTTPS: `python webar-edu-builder\scripts\serve.py pw4-socket-ring-radial-ar`
2. Scan Page 3 Section 5.0 of `PW4 DET10112` (or `target_preview.png` / `pw4-layout-marker.png`).
3. To deploy to GitHub Pages, publish `index.html`, `target.mind`, and `target_preview.png` from `pw4-socket-ring-radial-ar/`.
