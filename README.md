# Empire City · Map progress

The goal is to understand how visible models and collision line up in the first game before assessing whether a second-game map could work. No cross-game transfer has been demonstrated.

## C18 pier collision · offline validation passed

A new 180 × 180 × 60 box now fits in a reconstructed C18 package as record 106. All 106 original records survived the change. The proposed platform sits on the open boardwalk near the pier lamp, about 60.85 units above the deck.

[Read the placement, engine evidence and validation results](C18_PIER_COLLISION.md). The next step is a clean RPCS3 baseline. The expanded package has yet to be tested in game.

## 25 December 2026 checkpoint

| Area | Recorded result | Remaining question |
| --- | --- | --- |
| [Visible map](EC_REPORT.md) | 722 meshes and 14,747,769 visible faces in the reopened scene | Which remaining surfaces should be visible? |
| Coverage | 10,506 unique non-calibration matches | 561 surface samples remain |
| [Collision](EC_COLLISION.md) | Five sectors, 887 merged records, 312 embedded records | 499 active planes omitted from polygon export |

## What to verify next

A32 instance 870 is a useful negative test. Its local collision agrees with parts of the model, but none of four placement variants matched the merged collision. Applying the same transform to both would hide any placement error.

1. Compare independent draw transforms for A32 870 and C18 568.
2. Record the variant, landmark, expected position, observed position and error separately for each instance.
3. Check descriptor anchors and split edges on omitted planes before triangulating. Keep uncertain faces separate from confirmed geometry.

The linked reports preserve historical observations. Captures, models, game files and generated reports remain local. In-game collision response is still unverified.

## Tool suites

- [Collision Tools](https://github.com/fabiandolecki/inFAMOUS-Collision-Tools) — Check collision polygons, topology and alignment.
- [Empire City Tools](https://github.com/fabiandolecki/inFAMOUS-Empire-City-Tools) — Study cell placement, visibility and surface coverage.
- [RSX Tools](https://github.com/fabiandolecki/inFAMOUS-RSX-Tools) — Compare captured draws with scene geometry.
- [Texture Tools](https://github.com/fabiandolecki/inFAMOUS-Texture-Tools) — Inspect texture references and material assignments.
- [Runtime Tools](https://github.com/fabiandolecki/inFAMOUS-Runtime-Tools) — Prepare isolated tests and record runtime evidence.
- [Archive Tools](https://github.com/fabiandolecki/inFAMOUS-Archive-Tools) — Inspect archives and identify resources.
- [World Editor](https://github.com/fabiandolecki/inFAMOUS-World-Editor) — Inspect world records and experiment with geometry and placement.
- [Modding Toolkit](https://github.com/fabiandolecki/inFAMOUS-Modding-Toolkit) — Inventory and review external tools.

## Reading the reports

No installation is needed. To repeat measurements, follow the linked suite instructions and supply your own local inputs. The original captures and project databases are excluded.
