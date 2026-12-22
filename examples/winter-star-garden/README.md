# Hogwarts Herbology Nursery

**Preserved set:** 75969 Hogwarts Astronomy Tower · **Donors:** 10340 Wreath and 10311 Orchid

![Hogwarts Astronomy Tower and its outdoor nursery](overview.png)

A leaf canopy shades the growing bench beside the Hogwarts greenhouse. Across the aisle, a low seedbed and a potting table leave room to tend the plants. A small seedling crate stands by the open bed. Its two handles are built into the short ends, and the crate has its own submodel so it can be repositioned independently. The canopy uses foliage from the wreath. The specimen orchid uses white shield elements as petals, and sand-blue planter plates reappear in the nursery foundations.

## Modules and donor inventory

| Expansion module | Pieces |
| --- | ---: |
| Shaded growing bed with orchid | 110 |
| Open seedbed | 39 |
| Potting table | 33 |
| Portable seedling crate | 26 |
| **Total** | **208** |

| Donor set | Regular inventory | Used | Remaining |
| --- | ---: | ---: | ---: |
| 10340 Wreath | 1,194 | 169 | 1,025 |
| 10311 Orchid | 608 | 39 | 569 |
| **Both donors** | **1,802** | **208** | **1,594** |

The crate adds 23 wreath pieces and three sand-blue orchid plates. The theoretical inventory excludes spares and includes one brick separator per set, leaving 1,592 unused building pieces after both separators are set aside.

## Files

- [Expansion model](expansion.mpd) — four editable LDraw submodels. Open with a compatible editor and an LDraw parts library. The preserved tower appears in the renders and can be obtained separately below.
- [Inventory ledger](inventory.csv) — donor, part, color, module allocations and balances.
- [Verification record](verification.json) — placement counts, measured bounds, scan findings and scope.
- [Alternative view](alternate-view.png) and [rear view](rear-view.png) — additional angles on the same combined layout.

## Evidence and limitations

The combined scene contains 925 placement records from the community tower and 208 from the nursery. All four nursery modules sit at the same ground level. Their bounding boxes are separated from each other and from the tower. The crate sits approximately 10 mm from the open seedbed at the closest separating axis.

The expansion mesh scan considered 612 candidate pairs and reported six intersections inherited from the first three modules: four stem-to-flower contacts and two clip-to-shield contacts. The crate added no new flags. Its simplified connection graph links all 26 pieces. These checks do not establish clutch strength, handle load capacity or stability under gravity. Physical test building is outstanding. PNG lighting, glazing and textures are simplified.

## Sources and attribution

- Tower reconstruction: [75969-1.mpd by Stefan Frenz (smf), pinned source](https://github.com/anteloc/ldraw-lib/blob/606be1421f6c353d9f23f6c467e0be1812280455/models/75969-1.mpd), CCAL 2.0 / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). The renders retain the source arrangement and add the nursery.
- [LDraw parts and color definitions](https://library.ldraw.org/) from the credited LDraw authors, under their file-specific licenses. Stem-to-flower placements follow Massimo Maso's 24855c01 shortcut, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Donor inventory: [Rebrickable inventory data](https://rebrickable.com/downloads/), inventory IDs 238928 (10340-1) and 133716 (10311-1). Actual stock may vary.

