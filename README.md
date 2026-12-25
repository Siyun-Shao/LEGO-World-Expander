# LEGO World Expander

Design an extension for a LEGO set you want to keep, using parts from a set you’re ready to take apart. The [English prompt, v0.7](WORLD-EXPANDER-PROMPT.md) guides an AI assistant through design options, optional digital modeling and revisions based on the parts left in the box.

## Tide Bay • Old Fishing Harbour

![The completed Tide Bay scene with the Old Fishing Store, net loft, boat and shoreline planting](examples/tide-bay/v3/overview.png)

What can a Boutique Hotel become beside the Old Fishing Store? In this example, **21310 stays intact** and **10297 supplies the parts**. Follow one build through three revisions.

| [V1 · Working harbour](examples/tide-bay/v1) | [V2 · Roof and dock facilities](examples/tide-bay/v2) | [V3 · Coastal planting](examples/tide-bay/v3) |
| --- | --- | --- |
| ![Original harbour layout](examples/tide-bay/v1/expansion.png) | ![New roof, sorting shed and hoist](examples/tide-bay/v2/expansion.png) | ![Shoreline greenery](examples/tide-bay/v3/expansion.png) |
| 508 parts | 737 parts | 832 parts |

[Compare all three versions, download the expansion models and inspect the inventory ledgers](examples/tide-bay/README.md)

These previews use LDraw geometry. The example credits the community model of 21310 and documents conversion gaps, contact warnings and outstanding physical checks.

## Try it with your own sets

1. Open [WORLD-EXPANDER-PROMPT.md](WORLD-EXPANDER-PROMPT.md) and give the full prompt to your assistant.
2. Specify what to keep and what can be dismantled. Add photos, models or a parts inventory if available.
3. Choose a concept. Request digital modeling explicitly when you want a model and renders.
4. Review the result from several angles, check the parts ledger and choose what to improve.

```text
Keep: 21310 Old Fishing Store, including its opening back wall.
Donor: 10297 Boutique Hotel, excluding spare parts.
Goal: A working harbour with a rocky shoreline. Keep the tower visible.
Start with concept planning. Wait for my selection before modeling.
```

Version 0.7 adds a closer look at silhouettes, roof edges, exposed studs and interiors. The assistant checks those choices against actual model views and records what it could verify.

## Project files

- [Design and build prompt](WORLD-EXPANDER-PROMPT.md)
- [Agent instructions](AGENTS.md)
- [Building techniques and credits](MOC-reference-library/README.md)
- [Tide Bay case study](examples/tide-bay/README.md)
- [Roadmap and limitations](ROADMAP.md)

This experimental workflow requires an AI assistant. Digital modeling also requires compatible tools, part geometry and inventory data. No physical build has been certified.

## Status and provenance

- Creativity and modular scene planning are the primary research goals; results vary with the AI model, input quality and tool availability.
- Inventory checks in the case study use the theoretical regular donor set inventory, not physically counted bricks. Accurate rendering does not establish physical buildability.
- Tools and research worth exploring: [LDraw Nova](https://github.com/anteloc/ldraw-nova), [BrickAgent](https://github.com/kulits/BrickAgent), [BrickWright](https://github.com/AvaLovelace1/brickwright), [BrickBuilderMCP](https://github.com/jonx/BrickBuilderMCP), and [LEGO from my bricks](https://github.com/elcodabra/lego-build-inventory). These are related projects, not all integrated dependencies.
- Source data and contributors are credited in the reference library and case study. Third-party reference models remain under their own stated licenses. The original project content has no repository-wide license at this time; publication does not itself grant general reuse permissions.

LEGO is a trademark of the LEGO Group. This independent fan/research project is not sponsored, endorsed or affiliated with the LEGO Group.

