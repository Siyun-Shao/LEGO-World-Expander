# Midnight Metropole

**Preserved set:** 10297 Boutique Hotel · **Donor:** 21334 Jazz Quartet

![Combined model render](overview.png)

An original hotel-side jazz lounge and complementary streetscape, designed from the donor inventory while retaining the community digital reconstruction of the hotel. The scene uses separate placements rather than forcing one broad baseplate. This is a first digital iteration based on prompt v0.5, not a physically verified instruction set.

![Expansion detail](expansion-detail.png)

## Modules and material use

| Module | Donor pieces |
| --- | ---: |
| Open jazz lounge with raised stage, miniature instruments, bar and seating | 144 |
| Entrance canopy | 24 |
| Street bench | 6 |
| Two luggage objects | 14 |
| Two streetlights | 10 |
| Golden sculpture | 4 |
| Art colonnade | 36 |
| Record kiosk | 31 |
| Four small art objects | 24 |
| Gallery display cabinet | 15 |
| **Total (15 submodels)** | **308** |

The regular donor inventory has 1,606 parts (excluding spares). The model uses 308, leaving a theoretical 1,298 (19.18% used). All 46 part/color combinations used in the model were checked against the published inventory without exceeding those quantities. Actual physical shortages are unknown. The available ledger verifies used groups and aggregate color balances, not every unallocated part group.

## Files

- [Original expansion MPD](expansion.mpd): editable expansion with independent submodels; requires an LDraw part library. The hotel itself is not embedded in this public file.
- [Verified used inventory groups](inventory.csv), [remaining balance by color](remaining-by-color.csv).
- [Verification record](verification.json): placement counts, bounds, source identifiers and render checks.
- [Alternative view](alternate-view.png), [detail view](expansion-detail.png): rendered from the same underlying scene.

The attributed hotel reconstruction can be obtained separately from its original source. The public edition intentionally omits the imported full set model, combined GLB, large geometry bundle and internal iteration plans.

## Evidence and limitations

- 3,164 hotel placement records + 308 expansion placement records = 3,472 combined placements. The hotel placement count is not verification of its official packaged 3,066 pieces. Donor consumption excludes A entirely.
- Original hotel geometry/arrangement retained. The additions share its ground level with a 32 LDU (12.8 mm) boundary separation along Z; no claimed mechanical attachment. All external references needed for the render were resolved; PNGs simplify transparent materials, textures and lighting.
- Grid checks address standard vertical footprints and some support; actual curved contacts, lamp ornaments, connections, load-bearing and whole-model physical collisions remain unverified. This model is an early concept, not a mature MOC or real-world build guarantee.
- The open low-rise addition intentionally avoids obscuring the hotel. The instruments, furniture and cabinetry need refinement; the first round leaves substantial interesting materials unused.

## Possible next iteration (not modeled or deducted)

- Enrich the Art Deco side lounge or design a visually compatible entrance annex using plentiful black and tan elements, curves and tiles.
- Add entrance details, seating and a standalone mailbox, paying attention to remaining gold and reddish-brown pieces.
- Explore a corner scene, art planters or a reading pavilion; consider larger coherent sculptures using remaining black and white curves rather than repeating small ornaments.
- Improve the instruments and furniture. Audit the exact shared stock budget before approving multiple modules, and release parts only with approval if replacing an earlier module.

## Sources and attribution

- Preserved hotel reconstruction: [10297-1.mpd, anteloc/ldraw-lib, commit 606be1421f6c353d9f23f6c467e0be1812280455](https://github.com/anteloc/ldraw-lib/blob/606be1421f6c353d9f23f6c467e0be1812280455/models/10297-1.mpd), Philippe Hurbain [Philo], CCAL 2.0 / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), blob `0498b16fd1c986e67ad82665e1aedbc5ce25ae68`. Source arrangement preserved; positioning in the combined scene and rendered lighting differ.
- Genuine LDraw geometry and colors: same upstream commit, original contributors and file-specific licenses.
- Inventory: [BrickLists 21334-1](https://bricklists.com/sets/21334-1/) (Rebrickable inventory version 1) and [BrickLink catalog](https://www.bricklink.com/catalogItemInv.asp?S=21334-1).
- Technique references consulted: `nova-street-lantern`, `nova-swivel-armchair`, `dats-busstop`, `dats-mailbox` in the [MOC reference library](../../MOC-reference-library/README.md). General techniques and contextual ideas informed original designs; no entire reference models were imported. A mailbox was proposed for a later iteration.

The images depict the attributed community reconstruction alongside the project's additions and are not official set images or physical-build photographs.
