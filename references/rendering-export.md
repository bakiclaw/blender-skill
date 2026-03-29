# Blender 5.0: Rendering & Export Reference

## EEVEE Setup

**CRITICAL**: Engine identifier changed from `BLENDER_EEVEE_NEXT` to `BLENDER_EEVEE`.

```python
import bpy

scene = bpy.context.scene

# Set render engine
scene.render.engine = 'BLENDER_EEVEE'  # NOT 'BLENDER_EEVEE_NEXT'

# Render settings
scene.render.resolution_x = 1920
scene.render.resolution_y = 1080
scene.render.film_transparent = True

# EEVEE ambient occlusion — moved to view layer in 5.0
vl = bpy.context.view_layer
vl.eevee.ambient_occlusion_distance = 1.0

# Old API (REMOVED):
# scene.eevee.gtao_distance  — moved to view_layer.eevee.ambient_occlusion_distance
# scene.eevee.gtao_quality   — removed (did nothing since 4.2)
# scene.eevee.use_gtao       — removed (did nothing since 4.2)
```

## Cycles Setup

```python
import bpy

scene = bpy.context.scene
scene.render.engine = 'CYCLES'

cycles = scene.cycles
cycles.device = 'GPU'
cycles.samples = 256
cycles.use_denoising = True
cycles.denoiser = 'OPENIMAGEDENOISE'

# Cycles GPU minimum: sm_50 (~GeForce 900 cards) in 5.0
# AMD: Adrenalin 24.9.1+ or Radeon Pro 24.Q4+

# Volume rendering (new unbiased default in 5.0)
# For biased rendering (old behavior):
# scene.cycles.volume_sampling = 'BIASED'  # Restores step size controls

# Adaptive subdivision — no longer experimental
# Available directly on Subdivision Surface modifier
```

## Render Passes

**BREAKING**: Many render pass names expanded.

```python
import bpy

vl = bpy.context.view_layer

# Enable render passes
vl.use_pass_diffuse_color = True
vl.use_pass_glossy_color = True
vl.use_pass_z = True

# Pass name mapping (compositor node sockets):
# Old → New:
# 'DiffCol'  → 'Diffuse Color'
# 'GlossCol' → 'Glossy Color'
# 'TransCol' → 'Transmission Color'
# 'IndexMA'  → 'Material Index'
# 'IndexOB'  → 'Object Index'
# 'Z'        → 'Depth'

# New in 5.0: Render Time pass (Cycles)
# Visualizes time spent rendering each pixel
```

## Rendering from Script

```python
import bpy

scene = bpy.context.scene

# Render single frame
scene.render.filepath = "//output/render_"
bpy.ops.render.render(write_still=True)

# Render animation (new frame_start/frame_end args in 5.0)
bpy.ops.render.render(
    animation=True,
    frame_start=1,
    frame_end=100
)
```

## STL Export

```python
import bpy

# Export selected objects to STL
bpy.ops.wm.stl_export(
    filepath="//output/model.stl",
    check_existing=True,
    export_selected_objects=True,
    ascii_format=False,        # Binary STL (smaller)
    apply_modifiers=True,
    global_scale=1.0,
    use_scene_unit=True,
    forward_axis='Y',
    up_axis='Z',
)
```

## OBJ Export

```python
import bpy

bpy.ops.wm.obj_export(
    filepath="//output/model.obj",
    check_existing=True,
    export_selected_objects=True,
    apply_modifiers=True,
    export_uv=True,
    export_normals=True,
    export_materials=True,
    forward_axis='NEGATIVE_Z',
    up_axis='Y',
    global_scale=1.0,
)
```

## FBX Export/Import

**BREAKING**: New C++ FBX importer is default. Old Python importer is legacy.

```python
import bpy

# FBX Export (unchanged)
bpy.ops.export_scene.fbx(
    filepath="//output/model.fbx",
    check_existing=True,
    use_selection=True,
    apply_scale_options='FBX_SCALE_ALL',
    apply_unit_scale=True,
    mesh_smooth_type='FACE',
    use_mesh_modifiers=True,
)

# FBX Import — use new C++ importer in 5.0
bpy.ops.wm.fbx_import(
    filepath="//input/model.fbx",
)
# Old import (legacy, still works):
# bpy.ops.import_scene.fbx(filepath="...")
```

## USD Export/Import

```python
import bpy

# USD Export
bpy.ops.wm.usd_export(
    filepath="//output/scene.usdc",
    selected_objects_only=True,
    # visible_objects_only — REMOVED in 5.0
    export_textures_mode='EXPORT',  # Replaces removed export_textures
    allow_unicode=True,             # Default changed to True in 5.0
)

# USD Import
bpy.ops.wm.usd_import(
    filepath="//input/scene.usdc",
    import_subdivision=True,   # Renamed from import_subdiv
    property_import_mode='ALL',  # Renamed from attr_import_mode
)
```

## Alembic Export/Import

```python
import bpy

# Alembic Export
bpy.ops.wm.alembic_export(
    filepath="//output/scene.abc",
    selected=True,
    # visible_objects_only — REMOVED in 5.0
)

# Old API removed:
# Scene.alembic_export — use bpy.ops.wm.alembic_export

# Alembic Import
bpy.ops.wm.alembic_import(
    filepath="//input/scene.abc",
)
```

## Collada — REMOVED

Collada (.dae) import/export has been completely removed in 5.0. Use glTF, USD, or FBX instead.

## glTF Export

```python
import bpy

bpy.ops.export_scene.gltf(
    filepath="//output/model.glb",
    check_existing=True,
    export_format='GLB',  # 'GLB', 'GLTF_SEPARATE', 'GLTF_EMBEDDED'
    use_selection=True,
    export_apply=True,    # Apply modifiers
    export_texcoords=True,
    export_normals=True,
    export_materials='EXPORT',
)
```

## Color Management

```python
import bpy

scene = bpy.context.scene
cm = scene.display_settings

# Display device (5.0 adds new options)
cm.display_device = 'sRGB'  # or 'Rec.2100-PQ', 'Rec.2100-HLG', 'Display P3'

# View transform
scene.view_settings.view_transform = 'AgX'  # or 'Filmic', 'ACES 1.3', 'ACES 2.0', 'AgX HDR'

# Working space (new in 5.0)
# Default: Linear Rec.709
# Options: Linear Rec.2020, ACEScg
# Set via: Color Management > Working Space in Properties panel

# HDR video export:
# 1. Set display to Rec.2100-PQ or Rec.2100-HLG
# 2. Set codec to H.265 or AV1
# 3. Set bit depth to 10 or 12
```

## Image Format Settings (5.0 Change)

```python
import bpy

scene = bpy.context.scene
fmt = scene.render.image_settings

# BREAKING: Must set media_type before file_format in 5.0
fmt.media_type = 'IMAGE'  # Set this first
fmt.file_format = 'PNG'
fmt.color_mode = 'RGBA'
fmt.color_depth = '16'

# For video output
fmt.media_type = 'MOVIE'
fmt.file_format = 'FFMPEG'
scene.render.ffmpeg.format = 'MPEG4'
scene.render.ffmpeg.codec = 'H264'
```

## GPU Texture API

**BREAKING**: `Image.bindcode` removed. BGL module removed.

```python
import gpu
import bpy

# Load image as GPU texture (5.0 way)
image = bpy.data.images.load("/path/to/image.png")
texture = gpu.texture.from_image(image)

# When drawing in a Python draw handler, use:
# draw_texture_2d(is_scene_linear_with_rec709_srgb_target=True)
# or the IMAGE_SCENE_LINEAR_TO_REC709_SRGB builtin shader

# When drawing in Python draw handler with scene linear target:
# No conversion needed if render target is scene linear
# Otherwise use is_scene_linear_with_rec709_srgb_target=True
# or the IMAGE_SCENE_LINEAR_TO_REC709_SRGB builtin shader

# Old way (REMOVED):
# bindcode = image.bindcode  # AttributeError
# import bgl  # ModuleNotFoundError
```

## Common Pitfalls

1. **EEVEE engine ID**: `'BLENDER_EEVEE_NEXT'` → `'BLENDER_EEVEE'`. Scripts using the old ID will fail.
2. **EEVEE AO**: `scene.eevee.gtao_distance` moved to `view_layer.eevee.ambient_occlusion_distance`.
3. **Render pass names**: Abbreviated names like `'DiffCol'` and `'Z'` replaced with full names.
4. **FBX import**: Use `bpy.ops.wm.fbx_import` (new C++ importer), not `bpy.ops.import_scene.fbx`.
5. **USD options renamed**: `import_subdiv` → `import_subdivision`, `attr_import_mode` → `property_import_mode`.
6. **Collada removed**: No .dae support. Switch to glTF/USD/FBX.
7. **`visible_objects_only`**: Removed from Alembic and USD export.
8. **Image format**: Set `media_type` before `file_format`.
9. **BGL/Image.bindcode**: Both removed. Use `gpu.texture.from_image()`.
10. **Cycles volumes**: Default changed to unbiased sampling. Different noise/performance characteristics.
