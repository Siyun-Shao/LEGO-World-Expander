# LEGO World Expander

**A creative AI workflow for expanding existing brick-built worlds with the parts you already own.**

LEGO World Expander starts with a set you want to preserve, rather than a blank canvas. It treats other sets and loose bricks as a material pool, generates original MOC expansion concepts, and explores how architecture, scenery, everyday objects, and visual atmosphere can make the original set feel like part of a larger world.

This is an early experimental project. The current release contains a general-purpose prompt, an indexed collection of building-technique references, and two digital case studies. It is not a standalone app, automatic instruction generator, or physically certified building system.

## Examples

| Hogwarts Herbology Nursery | Midnight Metropole |
| --- | --- |
| Set 75969 + donors 10340 & 10311 | Set 10297 + donor 21334 |
| ![Hogwarts Herbology Nursery combined render](examples/winter-star-garden/overview.png) | ![Midnight Metropole combined render](examples/midnight-metropole/overview.png) |
| [Design notes and expansion model](examples/winter-star-garden/README.md) | [Design notes and expansion model](examples/midnight-metropole/README.md) |

Both previews are rendered from actual digital brick layouts and LDraw geometry, not AI-generated concept art. The preserved main sets are community models; their sources are credited in each example. Physical connection, collision and stability checks remain incomplete.

## What makes this workflow different?

- **Preserve the main set.** Expand rather than dismantle the model the user wants to keep.
- **Create across sets.** Reinterpret donor materials without inheriting their original themes.
- **Design the environment, not just a replacement model.** Explore atmosphere, architecture, landscaping, furniture, street amenities and other contextually relevant details. Storytelling is optional.
- **Use references selectively.** Independent ideation comes first; retrieve relevant technique examples when an appropriate scene or object emerges, then adapt designs to the actual materials.
- **Grow through iteration.** Reconcile donor consumption after each model and let remaining parts inspire the next additions. Do not consume the same stock twice or force 100% utilization.

## Quick start

1. Open [CREATIVE-PROMPT.md](CREATIVE-PROMPT.md) and provide it to an AI coding or conversational assistant.
2. Fill in the main set (A), donor sets (B/C/D), optional inventory and preferences. Photographs and digital models help, but are not mandatory for concept planning.
3. Compare candidate directions and select a design. Ask for digital modeling and model-derived rendering only when ready.
4. Review the combined scene, check actual inventory and connections, and decide which leftover-driven additions to pursue next.

Example input:

```text
A: 10297 Boutique Hotel — keep the original model intact.
B: 21334 Jazz Quartet — available as donor bricks.
Preferences: Explore suitable atmosphere and settings; prioritize original, coherent environmental MOCs.
Delivery: Creative planning first.
```

If your agent can access this repository, point it to the [MOC reference library](MOC-reference-library/README.md) and [agent instructions](AGENTS.md). For digital modeling, supply real subject models, actual donor inventories and LDraw-compatible geometry/tools. The prompt does not install software or require any single engine.

## Repository

| File or folder | Purpose |
| --- | --- |
| [CREATIVE-PROMPT.md](CREATIVE-PROMPT.md) | Current universal design prompt (v0.6) |
| [AGENTS.md](AGENTS.md) | Instructions for repository-aware coding agents |
| [MOC-reference-library/](MOC-reference-library/) | Searchable technique index, provenance, and licensed reference files |
| [examples/](examples/) | Two latest digital demonstrations, model data and previews |
| [ROADMAP.md](ROADMAP.md) | Research directions and known limitations |

## Status and provenance

- Creativity and modular scene planning are the primary research goals; results vary with the AI model, input quality and tool availability.
- Inventory checks in the examples use the theoretical regular donor set inventory, not physically counted bricks. Accurate rendering does not establish physical buildability.
- Tools and research worth exploring: [LDraw Nova](https://github.com/anteloc/ldraw-nova), [BrickAgent](https://github.com/kulits/BrickAgent), [BrickWright](https://github.com/AvaLovelace1/brickwright), [BrickBuilderMCP](https://github.com/jonx/BrickBuilderMCP), and [LEGO from my bricks](https://github.com/elcodabra/lego-build-inventory). These are related projects, not all integrated dependencies.
- Source data and contributors are credited in the reference library and example READMEs. Third-party reference models remain under their own stated licenses. The original project content has no repository-wide license at this time; publication does not itself grant general reuse permissions.

LEGO is a trademark of the LEGO Group. This independent fan/research project is not sponsored, endorsed or affiliated with the LEGO Group.

