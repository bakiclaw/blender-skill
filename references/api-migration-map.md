# Blender 5.x API Migration Map

Comprehensive old-to-new mapping for all breaking Python API changes in Blender 5.0, 5.1, and 5.2.

## Property Access

| Old (4.x and earlier) | New (5.0) | Notes |
|---|---|---|
| `obj['cycles']` | `obj.cycles.property_name` | Dict-like access to bpy.props-defined properties removed |
| `del obj['cycles']` | `obj.property_unset('cycles')` | Del syntax no longer works for RNA props |
| `obj['old_data']['old_prop']` | `sys_props = obj.bl_system_properties_get(); sys_props['old_data']['old_prop']` | Versioning via system properties |
| `obj.my_addon['my_prop']` (bypass getter) | Not supported — restructure code or use flag in getter/setter | Bypassing RNA property handling removed |
| bpy.props `get`/`set` for value transform | `get_transform`/`set_transform` callbacks | Faster; use when still storing in IDProperty |
| Read-only via `get` without `set` | `options={'READ_ONLY'}` flag or `get` without `set` (still works) | New explicit READ_ONLY option |
| `get`/`set` for value transform only | `get_transform`/`set_transform` callbacks | Several times faster; use when still storing in default IDProperty system |
| `set` without `get` defined | Error | Must define both or neither |
| Bypassing getter/setter via dict access | Not supported | Restructure code; use flag in getter/setter if needed |

## Compositor Nodes

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `scene.node_tree` | `scene.compositing_node_group` | Compositor tree is now its own data block |
| `scene.use_nodes = True` | Create tree manually: `bpy.data.node_groups.new("name", "CompositorNodeTree")` | `use_nodes` deprecated, always True |
| `CompositorNodeMath` | `ShaderNodeMath` | Math node unified |
| `CompositorNodeGamma` | `ShaderNodeGamma` | Gamma node unified |
| `CompositorNodeHueSat` | `ShaderNodeHueSaturation` | Hue/Sat node unified |
| `CompositorNodeMixRGB` | `ShaderNodeMix` | Mix node unified |
| `CompositorNodeRGBCurve` | `ShaderNodeRGBCurve` | RGB Curves unified |
| `CompositorNodeValToRGB` | `ShaderNodeValToRGB` | Color Ramp unified |
| `CompositorNodeSepRGBA` | `ShaderNodeSeparateColor` | Separate RGBA removed |
| `CompositorNodeCombRGBA` | `ShaderNodeCombineColor` | Combine RGBA removed |
| `CompositorNodeSepHSVA` | `ShaderNodeSeparateColor` (mode HSV) | Separate HSVA removed |
| `CompositorNodeCombHSVA` | `ShaderNodeCombineColor` (mode HSV) | Combine HSVA removed |
| `CompositorNodeSepYUVA` | Removed | No direct replacement |
| `CompositorNodeCombYUVA` | Removed | No direct replacement |
| `CompositorNodeSepYCCA` | Removed | No direct replacement |
| `CompositorNodeCombYCCA` | Removed | No direct replacement |
| `CompositorNodeMapValue` | `ShaderNodeMapRange` + `ShaderNodeClamp` | Map Value removed |
| `CompositorNodeComposite` | `NodeGroupOutput` (first input must be Color socket) | Composite node removed |
| `CompositorNodeTexture` | Use procedural texture nodes (Noise, Voronoi, etc.) | Texture node removed |
| `file_output_node.base_path` | `file_output_node.directory` | File Output redesigned |
| `file_output_node.file_slots` | `file_output_node.file_output_items` | Slots replaced by items |
| `file_output_node.file_slots[0].path` | `file_output_node.file_output_items[0].name` | Slot path → item name |
| `file_output_node.layer_slots` | Removed | Use file_output_items |
| Node `.variation = 'CLASSIC'` | `node.inputs['Variation'].default_value = 'CLASSIC'` | Options exposed as inputs |
| Normal node Dot output | Use Vector Math Dot Product node | Dot output removed |
| Z Combine node | Depth Combine node | Renamed |
| Sun Beams node | Glare node with Type='Sun Beams' | Sun Beams removed |
| Compositing Color output "RGBA" | "Color" | Socket renamed |

## Shading / Materials

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `mat.use_nodes = True` | No-op — materials always have node trees | Deprecated, always returns True |
| `world.use_nodes = True` | No-op — worlds always have node trees | Deprecated, always returns True |
| Point Density Texture node | Use Geometry Nodes (Mesh to Volume) | Removed |
| Sky Texture: `sun_direction`, `turbidity`, `ground_albedo` inputs | Removed | Use new Sky Texture parameters |

## EEVEE / Rendering

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `scene.render.engine = 'BLENDER_EEVEE_NEXT'` | `scene.render.engine = 'BLENDER_EEVEE'` | Engine ID renamed |
| `scene.eevee.gtao_distance` | `view_layer.eevee.ambient_occlusion_distance` | Moved to view layer |
| `scene.eevee.gtao_quality` | Removed | Did nothing since 4.2 |
| `scene.eevee.use_gtao` | Removed | Did nothing since 4.2 |
| Render pass `'DiffCol'` | `'Diffuse Color'` | Pass names expanded |
| Render pass `'GlossCol'` | `'Glossy Color'` | Pass names expanded |
| Render pass `'TransCol'` | `'Transmission Color'` | Pass names expanded |
| Render pass `'IndexMA'` | `'Material Index'` | Pass names expanded |
| Render pass `'IndexOB'` | `'Object Index'` | Pass names expanded |
| Render pass `'Z'` | `'Depth'` | Pass names expanded |

## Modeling / Mesh

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| Boolean solver `'FAST'` | `'FLOAT'` | Renamed in modifier and operator |
| `MeshUVLoopLayer.vertex_selection` | `mesh.uv_select_vert` (face-corner attribute) | UV selection now shared |
| `MeshUVLoopLayer.edge_selection` | `mesh.uv_select_edge` (face-edge attribute) | UV selection now shared |
| `BMLoopUV.select` | `BMLoop.uv_select_vert` | BMesh UV selection moved |
| `BMLoopUV.select_edge` | `BMLoop.uv_select_edge` | BMesh UV selection moved |
| UV layer `pin` property auto-creates attribute | Use `_ensure()` functions | Must explicitly ensure |
| `use_freestyle_mark` on mesh elements | `freestyle_edge` / `freestyle_face` attributes | Generic attributes now |

## Animation & Rigging

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `action.fcurves` | `channelbag.fcurves` (via slot) | Legacy Action API removed |
| `action.groups` | `channelbag.groups` (via slot) | Legacy Action API removed |
| `action.id_root` | `slot.target_id_type` | Moved to slot |
| `action.fcurves.new("loc", action_group="Name")` | `channelbag.fcurves.new("loc", group_name="Name")` | Param renamed |
| `context.space_data.action` (Dope Sheet) | `context.active_action` | Removed from Dope Sheet |
| `armature.bones[0].select` | `armature.edit_bones[0].select` (edit mode) or `obj.pose.bones[0].select` (pose mode) | Selection moved to pose bone |
| `armature.bones[0].select_head` | `armature.edit_bones[0].select_head` | Moved to edit bone |
| `armature.bones[0].select_tail` | `armature.edit_bones[0].select_tail` | Moved to edit bone |
| `armature.bones[0].hide` (object/pose mode) | `obj.pose.bones[0].hide` | Bone.hide now affects edit bone only |
| `INSERTKEY_XYZ_TO_RGB` flag | Removed | Non-functional, fully removed |
| `action.layer_prev` / `action.layer_next` operators | Removed | Already removed from UI |

## GPU

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| BGL module | Removed | Use `gpu` module |
| `Image.bindcode` | `gpu.texture.from_image(image)` | Use GPUTexture |
| GLSL shader source files | Removed | Use built-in shaders |
| `DEPTH24_STENCIL8` | Deprecated — uses depth32f | Still works but deprecated |
| `DEPTH_COMPONENT24` | Deprecated — uses depth32f | Still works but deprecated |
| `UINT_24_8` datatype | Deprecated — use `FLOAT` | Still works but deprecated |

## Assets

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `context.active_file` (asset shelf) | `context.asset` | Changed in asset shelf context |
| `bpy.types.AssetHandle` | `bpy.types.AssetRepresentation` | Type removed |
| `bpy.types.AssetCatalogPath` | Removed | Was unused |
| `UILayout.template_asset_view()` | Asset shelf API | Superseded |

## Image / Video

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| Set `file_format` directly | Set `media_type` first, then `file_format` | ImageFormatSettings changed |
| ImageTexture filter properties (`filter_type`, `use_mipmap`, etc.) | Removed | Did nothing since 2.80 |

## Annotations / Grease Pencil

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `bpy.types.GPencilStrokePoint` | `bpy.types.AnnotationStrokePoint` | Renamed |
| `bpy.types.GPencilStroke` | `bpy.types.AnnotationStroke` | Renamed |
| `bpy.types.GPencilFrame` | `bpy.types.AnnotationFrame` | Renamed |
| `bpy.types.GPencilLayer` | `bpy.types.AnnotationLayer` | Renamed |
| `bpy.types.GreasePencil` (annotation) | `bpy.types.Annotation` | Renamed |
| `bpy.data.grease_pencils` (annotations) | `bpy.data.annotations` | Renamed |
| `Scene.grease_pencil` | `Scene.annotation` | Renamed |
| `bpy.types.GreasePencilv3` | `bpy.types.GreasePencil` | v3 suffix removed |
| `bpy.data.grease_pencils_v3` | `bpy.data.grease_pencils` | v3 suffix removed |

## Paint / Sculpt

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `brush.sculpt_tool` | `brush.sculpt_brush_type` | `_tool` → `_brush_type` prefix |
| `scene.tool_settings.unified_paint_settings` | `scene.tool_settings.sculpt.unified_paint_settings` | Moved to mode-specific Paint struct |
| `scene.tool_settings.sculpt.radial_symmetry` | `mesh.radial_symmetry` | Moved to mesh |
| `brush.curve` | `brush.curve_distance_falloff` | Renamed |
| `brush.curve_preset` | `brush.curve_distance_falloff_preset` | Renamed |
| `brush.use_custom_icon` | Removed — use asset preview | Removed |
| `brush.icon_filepath` | Removed — use asset preview | Removed |

## Pipeline & I/O

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `bpy.ops.import_scene.fbx` | `bpy.ops.wm.fbx_import` | New C++ importer is default |
| `Scene.alembic_export` | Removed — use `bpy.ops.wm.alembic_export` | Deprecated since 2.8 |
| `visible_objects_only` (Alembic/USD export) | Removed | Option removed |
| USD `import_subdiv` | `import_subdivision` | Renamed |
| USD `attr_import_mode` | `property_import_mode` | Renamed |
| USD `export_textures` | `export_textures_mode` | Superseded |
| Collada (.dae) import/export | Removed entirely | Use glTF, USD, or FBX |

## VSE (Video Sequence Editor)

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `context.scene` for VSE | `context.workspace.sequencer_scene` or `context.sequencer_scene` | VSE uses separate scene |
| Strip `end_frame` property | `length` property | For image/effect strips |
| `context.scene` (for VSE) | `context.workspace.sequencer_scene` or `context.sequencer_scene` | VSE now uses separate scene context |
| Strip `end_frame` (image/effect) | `length` property | Controls duration relative to start |
| `context.active_sequence_strip` | `context.active_strip` | Renamed in 4.4, old removed in 5.0 |
| `context.selected_sequences` | `context.selected_strips` | Renamed |
| `bpy.types.Sequence` | `bpy.types.Strip` | Renamed in 4.4 |

## UI / Theme

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `UIList.layout_type` `'GRID'` | Removed | Enum value removed |
| `RNA_ADD` icon | Removed | Not used by Blender |
| `UILayout.emboss` `'RADIAL_MENU'` | `'PIE_MENU'` | Renamed |
| Per-editor `panelcolors` (header, back, sub_back) | Global `panel_header`, `panel_back`, `panel_sub_back` | Theme restructured |
| Per-editor `tab_active`, `tab_inactive`, `tab_outline` | Follow regular tab widget colors | Removed |

## Physics

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `PointCache.compression` | Removed — always compressed (ZSTD) | Property removed |
| LZO/LZMA compressed caches | Not loadable — must rebake | Only ZSTD supported |

## mathutils

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `Vector` underlying type float64 | float32 | Buffer protocol now native; precision reduced |
| N/A | `mathutils.geometry.intersect_point_line_segment` | New function added |

## Bundled Modules (Now Private)

These modules can no longer be imported by scripts:
`animsys_refactor`, `bl_console_utils`, `bl_i18n_utils`, `bl_previews_utils`, `bl_rna_utils`,
`bl_text_utils`, `bl_ui_utils`, `bpy_restrict_state`, `console_python`, `console_shell`,
`graphviz_export`, `keyingsets_utils`, `rna_info`, `rna_manual_reference`, `rna_xml`

## Node Editor

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `SpaceNodeEditor.geometry_nodes_type` | `SpaceNodeEditor.node_tree_sub_type` | Renamed |
| `SpaceNodeEditor.geometry_nodes_tool_tree` | `SpaceNodeEditor.selected_node_group` | Renamed |
| Tree interface item lookup | Now supports lookup by identifier | New capability |

## Logging / CLI

| Old (4.x) | New (5.0) | Notes |
|---|---|---|
| `--debug-cycles` | `--log cycles` | New logging system |
| `--debug-ffmpeg` | `--log video` | New logging system |
| `--verbose` | `--log-level [info\|debug\|trace]` | New logging system |
| `bpy.context` log category | `context` log category | Renamed |

---

# Blender 5.1 Changes (Released March 17, 2026)

## Python Version

| Old | New | Notes |
|---|---|---|
| Python 3.11 | Python 3.13 | Matches VFX Platform 2026 |
| User-site packages loaded | Not loaded by default | Use `--python-use-user-env` to restore |

## Brush Properties

| Old (5.0) | New (5.1) | Notes |
|---|---|---|
| `brush.use_airbrush = True` | `brush.stroke_method = 'AIRBRUSH'` | Consolidated into enum |
| `brush.use_anchor = True` | `brush.stroke_method = 'ANCHORED'` | Consolidated into enum |
| `brush.use_space = True` | `brush.stroke_method = 'SPACE'` | Consolidated into enum |
| `brush.use_line = True` | `brush.stroke_method = 'LINE'` | Consolidated into enum |
| `brush.use_curve = True` | `brush.stroke_method = 'CURVE'` | Consolidated into enum |
| `brush.use_restore_mesh = True` | `brush.stroke_method = 'DRAG_DOT'` | Consolidated into enum |

## VSE Strip Properties (Deprecated, removed in 6.0)

| Old (5.0) | New (5.1) | Notes |
|---|---|---|
| `strip.frame_final_duration` | `strip.duration` | Renamed for clarity |
| `strip.frame_final_start` | `strip.left_handle` | Renamed for clarity |
| `strip.frame_final_end` | `strip.right_handle` | Renamed for clarity |
| `strip.frame_offset_start` | `strip.left_handle_offset` | Renamed for clarity |
| `strip.frame_offset_end` | `strip.right_handle_offset` | Renamed for clarity |
| `strip.frame_duration` | `strip.content_duration` | Renamed for clarity |
| `strip.frame_start` | `strip.content_start` | Renamed for clarity |
| `strip.animation_offset_start` | `strip.content_trim_start` | Renamed for clarity |
| `strip.animation_offset_end` | `strip.content_trim_end` | Renamed for clarity |

## Operators

| Old (5.0) | New (5.1) | Notes |
|---|---|---|
| `sculpt.sample_color` | `paint.sample_color` | Merged into paint |
| `ANIM_OT_convert_legacy_action` | Removed | Actions auto-converted since 4.4 |

## Other

| Old (5.0) | New (5.1) | Notes |
|---|---|---|
| `UILayout.template_list` `columns` param | Deprecated | Ineffective since 5.0 |
| Mix node (color mode) preserves alpha | Now mixes alpha | Behavior change in compositor and GN |
| File Output items can't have `/` in names | Restored — directories in item names work again | Regression fix from 5.0 |

## Additions (5.1)

- `bpy.app.cachedir` — cache directory path
- `bpy.app.handlers.exit_pre` — handler called on Blender exit
- `window.find_playing_scene()` / `windows.find_playing()` — find playing scene/window
- AVIF image format support
- Shader Raycast node
- `sculpt.face_set_change_visibility` now takes `active_face_set` parameter

---

# Blender 5.2 LTS Changes (Alpha — Expected June 2026)

## Removed

| Old (5.1) | New (5.2) | Notes |
|---|---|---|
| `paint.eraser_brush` | Removed | No longer used |
| `paint.eraser_brush_asset_reference` | Removed | No longer used |

## Behavior Changes

| Change | Details |
|---|---|
| Evaluated GN meshes | No longer share name with object's original mesh |

## Additions (5.2)

- Annotation editing: `frame.strokes.new()`, `stroke.points.add()`, `stroke.points.remove()`, `frame.strokes.remove()`
- `gpu.init()` — initialize GPU backend in `--background` mode
- Compositor: Integer Vector sockets, Object sockets, Matrix sockets/nodes
- Compositor: Blank Image node, auto-keying for node gizmos
