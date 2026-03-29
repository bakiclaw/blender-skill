# Blender 5.0: Modifiers Reference

## Boolean Modifier

**CRITICAL**: Solver `'FAST'` renamed to `'FLOAT'`.

```python
import bpy

obj = bpy.context.active_object
cutter = bpy.data.objects["Cutter"]

# Add boolean modifier
mod = obj.modifiers.new(name="BoolDiff", type='BOOLEAN')
mod.operation = 'DIFFERENCE'  # 'UNION', 'INTERSECT', 'DIFFERENCE'
mod.solver = 'FLOAT'          # NOT 'FAST' — renamed in 5.0
mod.object = cutter

# Alternative: EXACT solver (slower but handles edge cases)
mod.solver = 'EXACT'

# Apply
bpy.context.view_layer.objects.active = obj
bpy.ops.object.modifier_apply(modifier=mod.name)
```

**Using `'FAST'` will raise an error** — there is no backward compatibility for this rename.

## Solidify Modifier

```python
import bpy

obj = bpy.context.active_object

mod = obj.modifiers.new(name="Solidify", type='SOLIDIFY')
mod.thickness = 0.02           # Wall thickness
mod.offset = -1.0              # -1 = inward, 0 = centered, 1 = outward
mod.use_even_offset = True     # Uniform thickness
mod.use_quality_normals = True # Better normals for non-planar faces

# For 3D printing: ensure manifold output
mod.use_rim = True             # Fill edges
mod.use_rim_only = False
```

## Subdivision Surface Modifier

```python
import bpy

obj = bpy.context.active_object

mod = obj.modifiers.new(name="Subdiv", type='SUBSURF')
mod.levels = 2           # Viewport subdivision
mod.render_levels = 3    # Render subdivision
mod.subdivision_type = 'CATMULL_CLARK'  # or 'SIMPLE'

# Cycles adaptive subdivision (no longer experimental in 5.0)
mod.use_limit_surface = True
```

## Array Modifier

Blender 5.0 adds a new Geometry Nodes-based Array modifier, but the legacy array modifier is still available:

```python
import bpy

obj = bpy.context.active_object

# Legacy array modifier
mod = obj.modifiers.new(name="Array", type='ARRAY')
mod.count = 5
mod.relative_offset_displace = (1.0, 0.0, 0.0)
mod.use_relative_offset = True

# Constant offset
mod.use_constant_offset = True
mod.constant_offset_displace = (2.0, 0.0, 0.0)

# Merge close vertices
mod.use_merge_vertices = True
mod.merge_threshold = 0.001
```

## Mirror Modifier

```python
import bpy

obj = bpy.context.active_object

mod = obj.modifiers.new(name="Mirror", type='MIRROR')
mod.use_axis = (True, False, False)  # Mirror on X
mod.use_bisect_axis = (True, False, False)  # Bisect on mirror axis
mod.use_clip = True  # Prevent vertices from crossing mirror plane
mod.merge_threshold = 0.001

# Mirror around another object
mirror_obj = bpy.data.objects["MirrorEmpty"]
mod.mirror_object = mirror_obj
```

## Decimate Modifier

```python
import bpy

obj = bpy.context.active_object

mod = obj.modifiers.new(name="Decimate", type='DECIMATE')
mod.decimate_type = 'COLLAPSE'  # 'COLLAPSE', 'UNSUBDIV', 'DISSOLVE'
mod.ratio = 0.5                 # Target 50% of faces

# For 3D printing: planar dissolve is often better
mod.decimate_type = 'DISSOLVE'
mod.angle_limit = 0.087  # ~5 degrees
```

## Remesh Modifier

```python
import bpy

obj = bpy.context.active_object

mod = obj.modifiers.new(name="Remesh", type='REMESH')
mod.mode = 'VOXEL'         # 'BLOCKS', 'SMOOTH', 'SHARP', 'VOXEL'
mod.voxel_size = 0.05      # Size in object space
mod.use_smooth_shade = True
mod.adaptivity = 0.0       # 0 = uniform, higher = adaptive
```

## Bevel Modifier

```python
import bpy

obj = bpy.context.active_object

mod = obj.modifiers.new(name="Bevel", type='BEVEL')
mod.width = 0.02
mod.segments = 3
mod.affect = 'EDGES'  # 'EDGES' or 'VERTICES'
mod.limit_method = 'ANGLE'
mod.angle_limit = 0.524  # ~30 degrees
mod.miter_outer = 'MITER_ARC'
```

## Shrinkwrap Modifier

```python
import bpy

obj = bpy.context.active_object
target = bpy.data.objects["TargetMesh"]

mod = obj.modifiers.new(name="Shrinkwrap", type='SHRINKWRAP')
mod.target = target
mod.wrap_method = 'NEAREST_SURFACEPOINT'  # 'NEAREST_VERTEX', 'PROJECT', 'NEAREST_SURFACEPOINT', 'TARGET_PROJECT'
mod.offset = 0.01  # Offset from target surface
```

## Weighted Normal Modifier

```python
import bpy

obj = bpy.context.active_object

mod = obj.modifiers.new(name="WeightedNormal", type='WEIGHTED_NORMAL')
mod.mode = 'FACE_AREA'  # 'FACE_AREA', 'CORNER_ANGLE', 'FACE_AREA_AND_ANGLE'
mod.weight = 50
mod.keep_sharp = True
```

## Modifier Stack Order and Application

```python
import bpy

obj = bpy.context.active_object

# Reorder: move modifier to index
bpy.ops.object.modifier_move_to_index(modifier="Boolean", index=0)

# Apply all modifiers
bpy.context.view_layer.objects.active = obj
for mod in obj.modifiers[:]:  # Copy list since applying modifies it
    try:
        bpy.ops.object.modifier_apply(modifier=mod.name)
    except RuntimeError as e:
        print(f"Cannot apply {mod.name}: {e}")

# Apply single modifier with context override
with bpy.context.temp_override(object=obj):
    bpy.ops.object.modifier_apply(modifier="Solidify")
```

## New Geometry Nodes-Based Modifiers (5.0)

Six new modifiers based on Geometry Nodes:
- **Array** — distributes along line, circle, curve, or custom transform
- **Scatter on Surface** — instances on mesh surface
- **Instance on Elements** — instances on points/edges/faces
- **Randomize Instances** — randomizes instance transforms
- **Curve to Tube** — cylindrical mesh from curve
- **Geometry Input** — copies geometry from another object

These are added the same way as other modifiers but are implemented as node groups.

## 3D Print Preparation Modifier Stack

Typical modifier stack for 3D print preparation:

```python
import bpy

obj = bpy.context.active_object
bpy.context.view_layer.objects.active = obj

# 1. Boolean cuts (use FLOAT solver)
for cutter_name in ["Cut1", "Cut2"]:
    cutter = bpy.data.objects[cutter_name]
    mod = obj.modifiers.new(name=f"Bool_{cutter_name}", type='BOOLEAN')
    mod.operation = 'DIFFERENCE'
    mod.solver = 'FLOAT'
    mod.object = cutter
    bpy.ops.object.modifier_apply(modifier=mod.name)

# 2. Solidify (if needed for shell)
mod = obj.modifiers.new(name="Solidify", type='SOLIDIFY')
mod.thickness = 2.0  # mm
mod.offset = -1.0
bpy.ops.object.modifier_apply(modifier=mod.name)

# 3. Remesh to clean topology
mod = obj.modifiers.new(name="Remesh", type='REMESH')
mod.mode = 'VOXEL'
mod.voxel_size = 0.5
bpy.ops.object.modifier_apply(modifier=mod.name)

# 4. Decimate to reduce file size
mod = obj.modifiers.new(name="Decimate", type='DECIMATE')
mod.ratio = 0.8
bpy.ops.object.modifier_apply(modifier=mod.name)
```

## Common Pitfalls

1. **Boolean solver**: `'FAST'` → `'FLOAT'`. This is the most common breakage for 3D print workflows.
2. **Modifier apply**: Always set `view_layer.objects.active` before calling `modifier_apply`.
3. **Adaptive subdivision**: No longer experimental in 5.0; always available on Subdivision Surface modifier.
4. **Multiresolution**: New "Conform Base" operation alongside "Apply Base".
5. **New array modifier**: The Geometry Nodes-based array exists alongside the legacy one.
