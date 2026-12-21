# Winter Star Garden

**Preserved set:** 75969 Hogwarts Astronomy Tower · **Donor:** 21334 Jazz Quartet

![Combined model render](overview.png)

This early creative test combines a preserved community reconstruction of the Astronomy Tower with an original winter landscape and an astronomical courtyard. It began as an approximate expansion-only prototype; the latest case combines both subjects and renders real LDraw part geometry. It predates prompt v0.5 and is an exploratory example, not a claim that the current prompt reproduces exactly this result.

## Modules and material use

| Module | Donor pieces |
| --- | ---: |
| Winter rock courtyard | 135 |
| Golden star garden | 78 |
| Snow bank | 15 |
| Stone approach extension | 13 |
| High rock ridge | 24 |
| Stone balustrade | 18 |
| Outdoor reading niche | 15 |
| Grand approach | 55 |
| **Total** | **353** |

The theoretical standard donor inventory contains 1,606 regular pieces (excluding spares). 353 parts were used in eight original submodels; 1,253 theoretically remain (about 22.0% used). The prototype checked 50 part/color groups against BrickLink's regular inventory; the latest combined render reused that model and ledger rather than rechecking the complete inventory. Actual physical shortages are unknown.

## Files

- [Original expansion MPD](expansion.mpd): eight editable independent submodels; requires an LDraw part library. The tower is not embedded in this public file.
- [Inventory](inventory.csv): part/color budget and per-module allocation.
- [Verification record](verification.json): geometry, placements and combined-render evidence.
- [Alternative view](alternate-view.png), [rear view](rear-view.png): rendered from the same combined model.

The source tower is credited below and can be obtained separately. This public edition intentionally omits the full imported subject model, combined GLB, large geometry/cache bundles and superseded prototypes.

## Evidence and limitations

- 925 tower placement records + 353 expansion placement records = 1,278 combined placements. The renderer resolved 664 external DAT dependencies. These are digital model records, not a verification of the official retail set count.
- The tower and expansion are arranged side by side, with a 12 LDU (approximately 4.8 mm) boundary gap along Z. There is no claimed mechanical attachment. The rendering uses simplified two-sided flat shading, without full transparency/texture representation.
- Internal collisions, valid physical connections, actual part availability and stability remain unverified. No construction instructions or BrickBuilderMCP certification are claimed.
- In a future iteration, improve natural rock/tree forms and consider more freestanding environmental MOCs rather than automatically adding large bases.

## Sources and attribution

- Preserved tower reconstruction: [75969-1.mpd, anteloc/ldraw-lib, commit 606be1421f6c353d9f23f6c467e0be1812280455](https://github.com/anteloc/ldraw-lib/blob/606be1421f6c353d9f23f6c467e0be1812280455/models/75969-1.mpd), Stefan Frenz [smf], CCAL 2.0 / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Source arrangement preserved; positioning in the combined scene and rendered lighting differ.
- Genuine LDraw geometry and color table: same upstream repository and commit; original LDraw contributors and file-specific license notices apply.
- Donor inventory: [BrickLink 21334-1](https://v2.bricklink.com/en-us/catalog/set/21334-1/inventory).

The images depict the attributed community reconstruction alongside the project's new design. They are model-derived renders, not official set images or real-world photographs.
