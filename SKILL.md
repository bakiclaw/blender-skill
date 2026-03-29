---
name: blender-5x
description: >
  Use this skill whenever generating, editing, or reviewing Blender Python (bpy) code targeting
  Blender 5.0 or later (5.0, 5.1, 5.2 LTS). Triggers include: any mention of Blender scripting,
  bpy module usage, Blender addon development, 3D modeling automation in Blender, boolean operations,
  mesh manipulation, material/node setup, modifier configuration, Cycles/EEVEE rendering,
  STL/OBJ/FBX export, or MCP-driven Blender control. Also trigger when user mentions Blender
  without specifying a version, as 5.x is the current release series. This skill prevents Claude
  from generating deprecated API calls that break in Blender 5.x. ALWAYS read this skill before
  writing any bpy code.
---

# Blender 5.x Python API Skill

**Covers**: Blender 5.0 (Nov 2025), 5.1 (Mar 2026), 5.2 LTS (Alpha)

## Critical Rules — Violations Will Break Code

1. **No dict-like property access on RNA props**: `obj['cycles']` is REMOVED for bpy.props-defined properties. Use typed attribute access: `obj.cycles.property_name`. Custom properties (user-defined) still use dict syntax.
2. **Boolean solver renamed**: `'FAST'` → `'FLOAT'`. Using `'FAST'` raises an error in the modifier AND the operator.
3. **mathutils precision change**: `Vector`/`Matrix` use float32 (was float64) due to native buffer protocol. Account for reduced precision in comparisons.
4. **Compositor node tree moved**: `scene.node_tree` REMOVED. Use `scene.compositing_node_group`. Create trees with `bpy.data.node_groups.new("name", "CompositorNodeTree")`.
5. **Compositor nodes unified**: Many `CompositorNode*` types replaced by `ShaderNode*` equivalents. `CompositorNodeMath` → `ShaderNodeMath`, `CompositorNodeGamma` → `ShaderNodeGamma`, etc.
6. **Compositor node options are inputs**: Access via `node.inputs['Name'].default_value`, not `node.attribute`.
7. **Composite node removed**: Use `NodeGroupOutput` (first input must be Color socket).
8. **Legacy Action API removed**: `action.fcurves`, `action.groups`, `action.id_root` are gone. Use slotted Action API with channelbags.
9. **`use_nodes` deprecated**: `material.use_nodes`, `world.use_nodes`, `scene.use_nodes` always return True. Do not set them.
10. **EEVEE engine ID changed**: `'BLENDER_EEVEE_NEXT'` → `'BLENDER_EEVEE'`.
11. **Bundled modules privatized**: Do not import `animsys_refactor`, `bl_console_utils`, `bl_i18n_utils`, `bl_previews_utils`, `bl_rna_utils`, `bl_text_utils`, `bl_ui_utils`, `bpy_restrict_state`, `console_python`, `console_shell`, `graphviz_export`, `keyingsets_utils`, `rna_info`, `rna_manual_reference`, `rna_xml`.
12. **BGL and Image.bindcode removed**: Use `gpu.texture.from_image(image)` and `gpu.types.GPUTexture`.
13. **PointCache.compression removed**: Caches are always ZSTD compressed. No LZO/LZMA support.
14. **FBX import changed**: Default importer is `bpy.ops.wm.fbx_import` (C++), not `bpy.ops.import_scene.fbx` (Python legacy).
15. **Collada removed**: No `.dae` import/export. Use glTF, USD, or FBX.
16. **Bone selection/visibility moved**: Selection is on `pose.bones[].select`, not `armature.bones[].select`. Visibility in pose mode is `pose.bones[].hide`.
17. **Render pass names expanded**: `'DiffCol'` → `'Diffuse Color'`, `'Z'` → `'Depth'`, etc.
18. **ImageFormatSettings.media_type**: Must set `media_type` before `file_format`.
19. **Annotation types renamed**: `GPencilStrokePoint` → `AnnotationStrokePoint`, `GreasePencil` → `Annotation`, `bpy.data.grease_pencils` (annotations) → `bpy.data.annotations`.
20. **Paint/Brush properties renamed**: `brush.sculpt_tool` → `brush.sculpt_brush_type`, `brush.curve` → `brush.curve_distance_falloff`, unified paint settings moved to mode-specific `Paint` struct.

### 5.1 Rules (March 2026)

21. **Python 3.13**: Blender 5.1+ uses Python 3.13. User-site packages no longer loaded by default.
22. **Brush stroke_method enum**: `brush.use_airbrush`, `use_anchor`, `use_space`, `use_line`, `use_curve` consolidated into `brush.stroke_method` enum (`'AIRBRUSH'`, `'ANCHORED'`, `'SPACE'`, `'LINE'`, `'CURVE'`, `'DRAG_DOT'`).
23. **sculpt.sample_color removed**: Merged into `paint.sample_color`.
24. **VSE strip time properties renamed**: `frame_final_duration` → `duration`, `frame_final_start` → `left_handle`, etc. Old names deprecated (removed in 6.0).
25. **Node tool idnames**: Must be globally unique in 5.1+. Open and save files to auto-fix.
26. **Mix node alpha**: Mix color mode now mixes alpha channel too (compositor and geometry nodes).

### 5.2 Rules (LTS Alpha)

27. **paint.eraser_brush removed**: Property and asset reference no longer exist.
28. **GN evaluated mesh names**: Evaluated meshes from Geometry Nodes no longer share name with object's original mesh.

## Router — Which Reference File to Read

| Task Domain | Read This File | Covers |
|---|---|---|
| Creating/editing meshes, vertices, edges, faces, booleans, bisect, UV | `references/mesh-operations.md` | bmesh, bpy.ops.mesh, boolean ops, UV selection changes, STL prep |
| Materials, shaders, node trees, textures, compositor nodes | `references/materials-nodes.md` | Principled BSDF, node creation, use_nodes removal, compositor tree changes, node renames |
| Modifiers (boolean, solidify, subdivision, array, mirror, etc.) | `references/modifiers.md` | FLOAT solver, modifier stack, new GN-based modifiers |
| Objects, collections, transforms, selection, coordinate spaces | `references/scene-management.md` | World/local coords, context overrides, custom properties, data-block names |
| Rendering, export (STL/OBJ/FBX/USD), color management | `references/rendering-export.md` | Cycles, EEVEE ID change, render passes, export operators, GPU API |
| Keyframes, actions, armatures, animation layers, bones | `references/animation-rigging.md` | Slotted Action API, channelbags, bone selection/visibility, drivers |
| Addon development, bpy.props, registration, GN modifier inputs | `references/addon-development.md` | Addon boilerplate, property callbacks, MCP patterns, 5.1/5.2 changes |
| Looking up what changed from 4.x | `references/api-migration-map.md` | Comprehensive old→new table for all 5.x breaking changes |

## Quick Reference — 20 Most Common Operations

### 1. Create a mesh object
```python
import bpy, bmesh
mesh = bpy.data.meshes.new("MyMesh")
obj = bpy.data.objects.new("MyObject", mesh)
bpy.context.collection.objects.link(obj)
bm = bmesh.new()
bmesh.ops.create_cube(bm, size=2.0)
bm.to_mesh(mesh)
bm.free()
bpy.context.view_layer.update()
```

### 2. Apply boolean modifier
```python
mod = obj.modifiers.new("Bool", type='BOOLEAN')
mod.operation = 'DIFFERENCE'
mod.solver = 'FLOAT'  # NOT 'FAST'
mod.object = cutter
bpy.context.view_layer.objects.active = obj
bpy.ops.object.modifier_apply(modifier=mod.name)
```

### 3. Create material with Principled BSDF
```python
mat = bpy.data.materials.new("Mat")
# mat.use_nodes = True  # DEPRECATED — not needed
bsdf = mat.node_tree.nodes.get("Principled BSDF")
bsdf.inputs["Base Color"].default_value = (0.8, 0.1, 0.1, 1.0)
obj.data.materials.append(mat)
```

### 4. Export to STL
```python
bpy.ops.wm.stl_export(
    filepath="//model.stl",
    export_selected_objects=True,
    ascii_format=False,
    apply_modifiers=True,
)
```

### 5. Set EEVEE render engine
```python
bpy.context.scene.render.engine = 'BLENDER_EEVEE'  # NOT 'BLENDER_EEVEE_NEXT'
```

### 6. Set Cycles render engine
```python
scene = bpy.context.scene
scene.render.engine = 'CYCLES'
scene.cycles.device = 'GPU'
scene.cycles.samples = 256
```

### 7. Create compositor node tree
```python
tree = bpy.data.node_groups.new("Comp", "CompositorNodeTree")
bpy.context.scene.compositing_node_group = tree
rlayers = tree.nodes.new("CompositorNodeRLayers")
output = tree.nodes.new("NodeGroupOutput")
tree.interface.new_socket(name="Image", in_out="OUTPUT", socket_type="NodeSocketColor")
tree.links.new(output.inputs["Image"], rlayers.outputs["Image"])
```

### 8. Add compositor math node
```python
tree = bpy.context.scene.compositing_node_group
math = tree.nodes.new("ShaderNodeMath")  # NOT CompositorNodeMath
math.operation = 'ADD'
```

### 9. Insert keyframes
```python
obj = bpy.data.objects["Cube"]
obj.location = (0, 0, 0)
obj.keyframe_insert("location", frame=1)
obj.location = (5, 0, 0)
obj.keyframe_insert("location", frame=50)
```

### 10. Create F-Curves (slotted Action API)
```python
from bpy_extras import anim_utils
action = bpy.data.actions.new("Anim")
slot = action.slots.new(id_type='OBJECT', name="Cube")
obj.animation_data_create().action = action
obj.animation_data.action_slot = slot
cb = anim_utils.action_ensure_channelbag_for_slot(action, slot)
fc = cb.fcurves.new("location", index=0, group_name="Location")
```

### 11. Select/deselect objects
```python
bpy.ops.object.select_all(action='DESELECT')
obj.select_set(True)
bpy.context.view_layer.objects.active = obj
```

### 12. Apply transforms
```python
bpy.context.view_layer.objects.active = obj
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)
```

### 13. Join objects
```python
bpy.ops.object.select_all(action='DESELECT')
for o in objects_to_join:
    o.select_set(True)
bpy.context.view_layer.objects.active = objects_to_join[0]
bpy.ops.object.join()
```

### 14. Add subdivision surface
```python
mod = obj.modifiers.new("Subdiv", type='SUBSURF')
mod.levels = 2
mod.render_levels = 3
```

### 15. Export to FBX
```python
bpy.ops.export_scene.fbx(
    filepath="//model.fbx",
    use_selection=True,
    apply_scale_options='FBX_SCALE_ALL',
    use_mesh_modifiers=True,
)
```

### 16. Import FBX (new C++ importer)
```python
bpy.ops.wm.fbx_import(filepath="//model.fbx")  # NOT import_scene.fbx
```

### 17. Context override for operator
```python
with bpy.context.temp_override(active_object=obj, selected_objects=[obj]):
    bpy.ops.object.shade_smooth()
```

### 18. Create world with HDRI
```python
world = bpy.data.worlds.new("World")
bpy.context.scene.world = world
bg = world.node_tree.nodes.get("Background")
env = world.node_tree.nodes.new("ShaderNodeTexEnvironment")
env.image = bpy.data.images.load("//hdri.exr")
world.node_tree.links.new(env.outputs["Color"], bg.inputs["Color"])
```

### 19. Bisect mesh
```python
import bmesh
from mathutils import Vector
bm = bmesh.new()
bm.from_mesh(obj.data)
bmesh.ops.bisect_plane(bm, geom=bm.verts[:]+bm.edges[:]+bm.faces[:],
    plane_co=Vector((0,0,0)), plane_no=Vector((0,0,1)), clear_inner=True)
bm.to_mesh(obj.data)
bm.free()
```

### 20. Set custom properties (still dict syntax)
```python
obj["my_prop"] = 42  # User custom properties still use dict syntax
# obj['cycles']  # BROKEN — RNA props no longer accessible this way
```

## Version Notes

- **5.0** (Nov 2025): Major breaking release. Compositor overhaul, legacy Action API removed, property access changes.
- **5.1** (Mar 2026): Python 3.13, brush stroke consolidation, VSE property renames, AVIF support, Raycast shader node.
- **5.2 LTS** (Alpha): Mostly additive. Annotation editing API, compositor Integer Vector sockets, GPU background init.

When the user doesn't specify a version, target **5.1** (latest stable). When they specify 5.0, omit 5.1+ features.

## Additional Context

This skill is designed to work alongside Blender MCP servers that send bpy code to a running
Blender instance. Every code snippet must be immediately executable in Blender 5.x's Python
console or via `exec()` without modification.

When writing code for MCP execution:
- Always include necessary imports at the top of each snippet
- Never assume prior state — check for object existence before operating on it
- Use `bpy.context.view_layer.update()` after operations that change the dependency graph
- Handle errors gracefully — MCP execution has no interactive debugger
- mathutils Vector is float32 — use appropriate epsilon for comparisons (e.g., 1e-5 not 1e-10)
- For addon development patterns, see `references/addon-development.md`
