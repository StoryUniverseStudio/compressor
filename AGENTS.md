# Compressor: notes for AI agents

One adjustable fridge compressor for Blender: a sealed steel case on rubber feet, with a starter box and pipes. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Compressor.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Compressor.blend", link=False) as (src, dst):
    dst.objects = ["Compressor"]
compressor = dst.objects[0]
bpy.context.scene.collection.objects.link(compressor)

modifier = compressor.modifiers["Compressor"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Height"]).value = 0.18
getattr(modifier.properties.inputs, ids["Dust"]).value = 0.9
compressor.update_tag()
```

## What to rely on

- **Origin:** under the middle, with the feet on Z = 0. The starter box is towards +X, and the pipes towards -X.
- **Material slots:** `Case`, `Rubber`, `Plastic`, `Pipe`. **UVs:** `UVMap`, in metres. **Attributes:** `wear` and `grime`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The pipes end in the open.** Hide their ends in a panel, or add your own pipe.

## Change it

The script is `compressor/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it from the front and from the pipe side, at all three detail levels.
