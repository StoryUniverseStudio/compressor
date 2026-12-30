# Compressor

One adjustable fridge compressor for Blender: a sealed steel case on rubber feet, with a starter box and pipes.

![A black fridge compressor on two steel plates with rubber feet](images/preview.jpg)

- **Modelled, not painted on:** a pressed case with its welded seam, two plates, rubber feet with bolts, a starter box and three bent pipes
- **Dust settles on top,** with materials that show dirt
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Compressor.blend`, or append the **Compressor** object to your scene. Select it and change the settings in its **Compressor** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: **Case** goes with [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), **Rubber** and **Plastic** with [Plastic](https://github.com/StoryUniverseStudio/plastic), and **Pipe** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

It stands on the floor, and the origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Width, Depth, Height | The size. Height includes the feet |
| Pipes | How far the pipes stick out. 0 leaves them off |
| Dust | On top, for materials that show dirt |
| Seed | Slightly different wear for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Case, Rubber, Plastic, Pipe | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | What it is |
|---|---|
| Compressor 150 | 150 mm high, for a small fridge |
| Compressor 150 without pipes | The same, to add your own pipes |
| Compressor 200 | 200 mm high |

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

The size, pipes and details are estimates, from general knowledge of small sealed compressors. It isn't a copy of any maker's. It's made to go with [Mini fridge](https://github.com/StoryUniverseStudio/mini-fridge).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
