# Blender 5.0: Scene Management Reference

## Creating and Linking Objects

```python
import bpy

# Create a new mesh object
mesh = bpy.data.meshes.new("CubeMesh")
obj = bpy.data.objects.new("Cube", mesh)

# Link to the active collection
bpy.context.collection.objects.link(obj)

# Or link to a specific collection
collection = bpy.data.collections["MyCollection"]
collection.objects.link(obj)

# Set as active
bpy.context.view_layer.objects.active = obj
obj.select_set(True)

# Update dependency graph
bpy.context.view_layer.update()
```

## Collections

```python
import bpy

# Create collection
coll = bpy.data.collections.new("Parts")
bpy.context.scene.collection.children.link(coll)

# Move object to collection
obj = bpy.data.objects["Cube"]
# Unlink from current collections
for c in obj.users_collection:
    c.objects.unlink(obj)
# Link to target
coll.objects.link(obj)

# Nest collections
parent_coll = bpy.data.collections["Assembly"]
child_coll = bpy.data.collections.new("SubAssembly")
parent_coll.children.link(child_coll)

# Toggle collection visibility
layer_coll = bpy.context.view_layer.layer_collection.children["Parts"]
layer_coll.exclude = True  # Exclude from view layer
```

## Collection Exporters (New in 5.0)

```python
import bpy

collection = bpy.data.collections["ExportParts"]

# Create exporter
exporter = collection.exporters.new('IO_FH_alembic', name="Alembic")

# Remove exporter
# collection.exporters.remove(exporter)

# Reorder exporters
# collection.exporters.move(0, 1)
```

## Transforms

```python
import bpy
from mathutils import Vector, Matrix, Euler

obj = bpy.data.objects["Cube"]

# Set location, rotation, scale
obj.location = (1.0, 2.0, 3.0)
obj.rotation_euler = Euler((0.0, 0.0, 1.5708), 'XYZ')  # 90 degrees Z
obj.scale = (2.0, 2.0, 2.0)

# Get world matrix
world_mat = obj.matrix_world

# Convert local to world coordinates
local_point = Vector((1, 0, 0))
world_point = world_mat @ local_point

# Convert world to local coordinates
local_point = world_mat.inverted() @ world_point

# Apply transforms (freeze)
bpy.context.view_layer.objects.active = obj
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)
```

## Context Overrides (Temporary)

```python
import bpy

# Temporary context override for operators
obj = bpy.data.objects["Cube"]

with bpy.context.temp_override(
    active_object=obj,
    selected_objects=[obj],
    object=obj
):
    bpy.ops.object.shade_smooth()

# Context logging (new in 5.0)
my_objects = [bpy.context.scene.camera]
with bpy.context.temp_override(selected_objects=my_objects) as override:
    override.logging_set(True)  # Log accessed context members
    bpy.ops.object.delete()
```

## Selection

```python
import bpy

# Deselect all
bpy.ops.object.select_all(action='DESELECT')

# Select objects by name
for name in ["Part1", "Part2"]:
    obj = bpy.data.objects.get(name)
    if obj:
        obj.select_set(True)

# Set active object
bpy.context.view_layer.objects.active = bpy.data.objects["Part1"]

# Get selected objects
selected = bpy.context.selected_objects

# Select by type
for obj in bpy.data.objects:
    if obj.type == 'MESH':
        obj.select_set(True)

# Select objects in a collection
for obj in bpy.data.collections["Parts"].objects:
    obj.select_set(True)
```

## Object Duplication

```python
import bpy

# Duplicate (full copy)
bpy.ops.object.select_all(action='DESELECT')
bpy.data.objects["Cube"].select_set(True)
bpy.context.view_layer.objects.active = bpy.data.objects["Cube"]
bpy.ops.object.duplicate(linked=False)
new_obj = bpy.context.active_object

# Duplicate via data API (more control)
src = bpy.data.objects["Cube"]
new_mesh = src.data.copy()
new_obj = src.copy()
new_obj.data = new_mesh
bpy.context.collection.objects.link(new_obj)

# Linked duplicate (shares mesh data)
linked_obj = src.copy()  # Don't copy .data
bpy.context.collection.objects.link(linked_obj)
```

## Deleting Objects

```python
import bpy

# Delete by name
obj = bpy.data.objects.get("Cube")
if obj:
    bpy.data.objects.remove(obj, do_unlink=True)

# Delete selected
bpy.ops.object.delete(use_global=False)

# Delete orphan data
bpy.ops.outliner.orphans_purge(do_local_ids=True, do_linked_ids=True, do_recursive=True)
```

## Parent-Child Relationships

```python
import bpy

parent = bpy.data.objects["Parent"]
child = bpy.data.objects["Child"]

# Set parent
child.parent = parent

# Set parent with transform preservation
child.parent = parent
child.matrix_parent_inverse = parent.matrix_world.inverted()

# Clear parent
child.parent = None

# Parent to bone
armature = bpy.data.objects["Armature"]
child.parent = armature
child.parent_type = 'BONE'
child.parent_bone = "BoneName"
```

## Scene Properties

```python
import bpy

scene = bpy.context.scene

# Frame range
scene.frame_start = 1
scene.frame_end = 250
scene.frame_current = 1
scene.frame_step = 1

# Units
scene.unit_settings.system = 'METRIC'
scene.unit_settings.length_unit = 'MILLIMETERS'
scene.unit_settings.scale_length = 0.001

# Render settings
scene.render.resolution_x = 1920
scene.render.resolution_y = 1080
scene.render.resolution_percentage = 100
```

## Data-Block Names (5.0 Change)

Data-block names can now be up to 255 bytes (was 63).

```python
import bpy

# This now works (was too long before)
mesh = bpy.data.meshes.new("This_is_a_very_long_mesh_name_that_exceeds_63_bytes_easily_and_more")

# Caution: Windows NTFS only supports 255 chars in file names
# Long data-block names can cause issues with file paths
```

## Custom Properties

**BREAKING**: Dict-like access to `bpy.props`-defined properties removed.

```python
import bpy

obj = bpy.context.active_object

# Custom properties (user-defined) — still work with dict syntax
obj["my_custom_prop"] = 42
val = obj["my_custom_prop"]

# RNA properties (bpy.props-defined) — dict access REMOVED
# obj['cycles']  # BROKEN in 5.0
# Use typed attribute access instead:
# obj.cycles.property_name

# Cleanup old addon IDProperties from pre-5.0 files
for ob in bpy.data.objects:
    if 'my_addon' in ob:
        del ob['my_addon']  # Remove duplicated system properties
```

## Iterate All File Paths (New in 5.0)

```python
import bpy

def repath(path):
    """Callback to modify file paths."""
    return path.replace("//old_folder/", "//new_folder/")

# Process all file paths in the blend file
bpy.data.file_path_foreach(repath)
```

## Common Pitfalls

1. **Dict property access**: `obj['cycles']` no longer works for bpy.props-defined properties. Use typed attribute access.
2. **IDProperty duplication**: Opening pre-5.0 files may duplicate IDProperties into system storage. Clean up with `del obj['addon_name']`.
3. **Data-block name length**: Now 255 bytes. Watch for Windows NTFS path length issues.
4. **`bl_system_properties_get()`**: New function for accessing system properties during versioning.
5. **Context logging**: New `override.logging_set(True)` helps debug context override issues.
