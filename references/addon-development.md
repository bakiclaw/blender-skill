# Blender 5.x: Addon Development Reference

## Addon Boilerplate (5.0+)

```python
bl_info = {
    "name": "My Addon",
    "author": "Author Name",
    "version": (1, 0, 0),
    "blender": (5, 0, 0),
    "location": "View3D > Sidebar > My Addon",
    "description": "Short description",
    "category": "Object",
}

import bpy
from bpy.props import (
    StringProperty,
    BoolProperty,
    IntProperty,
    FloatProperty,
    EnumProperty,
    PointerProperty,
)
from bpy.types import (
    Operator,
    Panel,
    PropertyGroup,
)


class MyAddonProperties(PropertyGroup):
    # Standard properties — stored in default IDProperty system
    my_float: FloatProperty(
        name="Value",
        default=1.0,
        min=0.0,
        max=10.0,
    )

    my_enum: EnumProperty(
        name="Mode",
        items=[
            ('OPTION_A', "Option A", "First option"),
            ('OPTION_B', "Option B", "Second option"),
        ],
        default='OPTION_A',
    )

    # Read-only property (new in 5.0)
    my_readonly: FloatProperty(
        name="Computed",
        options={'READ_ONLY'},  # New 5.0 flag
    )


class MY_ADDON_OT_example(Operator):
    bl_idname = "my_addon.example"
    bl_label = "Example Operator"
    bl_options = {'REGISTER', 'UNDO'}

    def execute(self, context):
        props = context.scene.my_addon
        self.report({'INFO'}, f"Value: {props.my_float}")
        return {'FINISHED'}


class MY_ADDON_PT_panel(Panel):
    bl_label = "My Addon"
    bl_idname = "MY_ADDON_PT_panel"
    bl_space_type = 'VIEW_3D'
    bl_region_type = 'UI'
    bl_category = "My Addon"

    def draw(self, context):
        layout = self.layout
        props = context.scene.my_addon
        layout.prop(props, "my_float")
        layout.prop(props, "my_enum")
        layout.operator("my_addon.example")


classes = (
    MyAddonProperties,
    MY_ADDON_OT_example,
    MY_ADDON_PT_panel,
)


def register():
    for cls in classes:
        bpy.utils.register_class(cls)
    bpy.types.Scene.my_addon = PointerProperty(type=MyAddonProperties)


def unregister():
    del bpy.types.Scene.my_addon
    for cls in reversed(classes):
        bpy.utils.unregister_class(cls)


if __name__ == "__main__":
    register()
```

## Subclassing: super().__init__ Required (Since 4.4)

Custom types that define `__init__` or `__new__` **must** call the parent constructor:

```python
class MyRenderEngine(bpy.types.RenderEngine):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        # Custom initialization here
```

Failing to call `super().__init__()` will cause errors.

## bpy.props: get_transform / set_transform (New in 5.0)

For properties that transform values but still use default IDProperty storage, use the faster
`get_transform`/`set_transform` instead of `get`/`set`:

```python
def clamp_transform(self):
    """Transform callback — modify value, still stored in IDProperty."""
    return max(0.0, self)

def set_clamp_transform(self, value):
    """Set transform — modify before storage."""
    return max(0.0, value)

class MyProps(PropertyGroup):
    # get_transform/set_transform: faster, still uses IDProperty storage
    clamped_value: FloatProperty(
        name="Clamped",
        get_transform=clamp_transform,
        set_transform=set_clamp_transform,
    )
```

### Rules for get/set vs get_transform/set_transform

| Rule | Details |
|---|---|
| `get`/`set` | For storing data OUTSIDE the default IDProperty system |
| `get_transform`/`set_transform` | For transforming values while still using IDProperty storage (several times faster) |
| `set` without `get` | **Error in 5.0** — must define both or neither |
| `get` without `set` | Forces property to be read-only (unchanged behavior) |
| Same property with both `get` and `get_transform` | Not typical — choose one approach |
| `options={'READ_ONLY'}` | New explicit read-only flag (preferred over get-without-set) |

## Property Access: What Changed in 5.0

```python
# CUSTOM properties (user-defined) — still use dict syntax
obj["my_custom_key"] = 42
val = obj["my_custom_key"]

# RNA properties (bpy.props-defined) — dict access REMOVED
# obj['my_addon']  # BROKEN — KeyError or wrong data
# Use typed attribute access:
val = obj.my_addon.my_float

# Resetting properties
obj.property_unset('my_addon')  # Works
# del obj['my_addon']  # Only for actual custom properties

# Versioning from pre-5.0 files
sys_props = obj.bl_system_properties_get()
old_val = sys_props['old_addon']['old_prop']
```

## Accessing Geometry Nodes Modifier Inputs

```python
import bpy

obj = bpy.data.objects["MyObject"]

# Find the Geometry Nodes modifier
mod = obj.modifiers.get("GeometryNodes")
if mod and mod.type == 'NODES':
    # Access the node group
    node_group = mod.node_group

    # Set input values by identifier
    # Get the identifier from the node group interface
    for item in node_group.interface.items_tree:
        if item.item_type == 'SOCKET' and item.in_out == 'INPUT':
            print(f"Input: {item.name} ({item.identifier})")

    # Set a float input
    mod[mod.node_group.interface.items_tree["Value"].identifier] = 2.5

    # Set an integer input
    mod[mod.node_group.interface.items_tree["Count"].identifier] = 10

    # Set an object input (use the identifier from interface)
    # For object/collection inputs, use the _use and _id pattern:
    identifier = mod.node_group.interface.items_tree["Target"].identifier
    mod[identifier] = bpy.data.objects["Target"]
```

### Setting GN Modifier Inputs (Simpler Pattern)

```python
import bpy

obj = bpy.data.objects["MyObject"]
mod = obj.modifiers["GeometryNodes"]

# List all input identifiers
for key in mod.keys():
    print(f"  {key}: {mod[key]}")

# Set by key (the identifier string)
mod["Socket_2"] = 5.0  # Float
mod["Socket_3"] = True  # Boolean
```

## Modal Operators

```python
class MY_ADDON_OT_modal(Operator):
    bl_idname = "my_addon.modal_op"
    bl_label = "Modal Operator"

    def modal(self, context, event):
        if event.type == 'MOUSEMOVE':
            # Handle mouse move
            return {'RUNNING_MODAL'}
        elif event.type == 'LEFTMOUSE':
            # Confirm
            return {'FINISHED'}
        elif event.type in {'RIGHTMOUSE', 'ESC'}:
            # Cancel
            return {'CANCELLED'}
        return {'RUNNING_MODAL'}

    def invoke(self, context, event):
        context.window_manager.modal_handler_add(self)
        return {'RUNNING_MODAL'}
```

## Timers and Handlers

```python
import bpy

# Timer — run function periodically
def my_timer():
    print("Timer fired")
    return 1.0  # Repeat in 1 second (None to stop)

bpy.app.timers.register(my_timer)

# Handlers — run on events
def on_load(dummy):
    print("File loaded")

bpy.app.handlers.load_post.append(on_load)

# Exit handler (new in 5.1)
def on_exit(dummy):
    print("Blender exiting")

bpy.app.handlers.exit_pre.append(on_exit)

# Depsgraph update handler
def on_depsgraph_update(scene, depsgraph):
    for update in depsgraph.updates:
        print(f"Updated: {update.id.name}")

bpy.app.handlers.depsgraph_update_post.append(on_depsgraph_update)
```

## MCP Execution Patterns

When writing code for MCP (Model Context Protocol) execution in a live Blender:

```python
import bpy

def safe_execute():
    """Pattern for MCP-safe code execution."""
    # Always include imports
    import bpy
    from mathutils import Vector, Matrix

    # Check object existence before operating
    obj = bpy.data.objects.get("Cube")
    if obj is None:
        return {"error": "Object 'Cube' not found"}

    # Set active and select
    bpy.context.view_layer.objects.active = obj
    obj.select_set(True)

    # Perform operation
    mod = obj.modifiers.new("Bool", type='BOOLEAN')
    mod.solver = 'FLOAT'  # NOT 'FAST'

    # Update dependency graph
    bpy.context.view_layer.update()

    return {"success": True, "modifier": mod.name}
```

### MCP Best Practices
- Always include `import bpy` at the top
- Check `bpy.data.objects.get()` before accessing objects
- Call `bpy.context.view_layer.update()` after dependency graph changes
- Return structured data (dict) for MCP response parsing
- Use `try/except` for operations that may fail
- Never assume modal state — MCP has no interactive UI

## IDProperty Cleanup for Pre-5.0 Files

When upgrading addons, clean up duplicated IDProperties:

```python
import bpy

def cleanup_old_properties():
    """Remove duplicated IDProperties from pre-5.0 blendfiles."""
    addon_name = "my_addon"
    for ob in bpy.data.objects:
        if addon_name in ob:
            del ob[addon_name]
    # Also clean other ID types if your addon uses them:
    for mat in bpy.data.materials:
        if addon_name in mat:
            del mat[addon_name]
```

**Warning**: Only delete properties you own. Don't remove actual user Custom Properties.

## Python 3.13 (Blender 5.1+)

Blender 5.1 upgraded to Python 3.13. Key impacts:
- User-site-directory no longer loaded by default (use `--python-use-user-env` to restore)
- Matches VFX Platform 2026
- Check compatibility of any third-party packages

```python
import sys
print(sys.version)  # 3.13.x in Blender 5.1+
```

## Brush Stroke Method (5.1 Change)

Multiple brush boolean properties consolidated into `brush.stroke_method`:

```python
# Old (5.0 and earlier):
# brush.use_airbrush = True
# brush.use_anchor = True
# brush.use_space = True
# brush.use_line = True
# brush.use_curve = True

# New (5.1+):
brush.stroke_method = 'AIRBRUSH'   # was use_airbrush
brush.stroke_method = 'ANCHORED'   # was use_anchor
brush.stroke_method = 'SPACE'      # was use_space
brush.stroke_method = 'LINE'       # was use_line
brush.stroke_method = 'CURVE'      # was use_curve
brush.stroke_method = 'DRAG_DOT'   # was use_restore_mesh
```

## Useful New APIs

### 5.0
- `bpy.data.file_path_foreach()` — iterate/modify all file paths in blend file
- `collection.exporters.new/remove/move()` — collection exporter management
- `mathutils.geometry.intersect_point_line_segment` — clamped line intersection
- `override.logging_set(True)` — context member logging
- `render.render(frame_start=, frame_end=)` — frame range in render operator

### 5.1
- `bpy.app.cachedir` — cache directory path
- `bpy.app.handlers.exit_pre` — exit handler
- `window.find_playing_scene()` — find playing scene
- AVIF image format support
- Shader Raycast node

### 5.2
- `frame.strokes.new()` / `stroke.points.add()` — annotation editing
- `gpu.init()` — initialize GPU in background mode
- Compositor: Integer Vector sockets, Object sockets, Matrix nodes

## Common Pitfalls

1. **super().__init__()**: Required in all subclassed Blender types since 4.4. Omitting it crashes.
2. **Property access**: `obj['addon_name']` no longer accesses RNA properties. Use typed attributes.
3. **get/set callbacks**: `set` without `get` is now an error. Use `get_transform`/`set_transform` when possible.
4. **READ_ONLY flag**: Prefer `options={'READ_ONLY'}` over `get`-without-`set` pattern.
5. **Python 3.13**: User-site packages not loaded by default in 5.1+.
6. **Brush stroke_method**: Boolean properties consolidated into enum in 5.1.
7. **Node tool idnames**: Must be globally unique in 5.1+. Open and save files to auto-fix.
8. **paint.eraser_brush**: Removed in 5.2.
