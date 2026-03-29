# Blender 5.0: Mesh Operations Reference

## Creating a Mesh Object

```python
import bpy
import bmesh

# Create mesh data
mesh = bpy.data.meshes.new("MyMesh")
obj = bpy.data.objects.new("MyObject", mesh)

# Link to active collection
bpy.context.collection.objects.link(obj)

# Build mesh with bmesh
bm = bmesh.new()
bmesh.ops.create_cube(bm, size=2.0)
bm.to_mesh(mesh)
bm.free()

# Update the scene
bpy.context.view_layer.update()
```

## Boolean Operations

**CRITICAL**: The boolean solver `'FAST'` was renamed to `'FLOAT'` in 5.0.

### Via Modifier

```python
import bpy

obj = bpy.context.active_object
cutter = bpy.data.objects["Cutter"]

# Add boolean modifier
bool_mod = obj.modifiers.new(name="Boolean", type='BOOLEAN')
bool_mod.operation = 'DIFFERENCE'  # 'UNION', 'INTERSECT', 'DIFFERENCE'
bool_mod.solver = 'FLOAT'  # NOT 'FAST' — renamed in 5.0
bool_mod.object = cutter

# Apply the modifier
bpy.context.view_layer.objects.active = obj
bpy.ops.object.modifier_apply(modifier=bool_mod.name)
```

### Via Operator (Edit Mode)

```python
import bpy

# Select objects: active = target, selected = cutter
bpy.ops.object.select_all(action='DESELECT')
cutter = bpy.data.objects["Cutter"]
target = bpy.data.objects["Target"]
cutter.select_set(True)
target.select_set(True)
bpy.context.view_layer.objects.active = target

# Boolean operation
bpy.ops.mesh.intersect_boolean(
    operation='DIFFERENCE',
    solver='FLOAT'  # NOT 'FAST'
)
```

## Bisect (Cut Mesh with Plane)

```python
import bpy
import bmesh
from mathutils import Vector

obj = bpy.context.active_object
mesh = obj.data

bm = bmesh.new()
bm.from_mesh(mesh)

# Bisect: plane_co = point on plane, plane_no = plane normal
result = bmesh.ops.bisect_plane(
    bm,
    geom=bm.verts[:] + bm.edges[:] + bm.faces[:],
    plane_co=Vector((0, 0, 0)),
    plane_no=Vector((0, 0, 1)),
    clear_inner=True,   # Remove geometry below plane
    clear_outer=False,
)

bm.to_mesh(mesh)
bm.free()
mesh.update()
```

## Mesh Selection

```python
import bpy
import bmesh

obj = bpy.context.active_object
bpy.ops.object.mode_set(mode='EDIT')

bm = bmesh.from_edit_mesh(obj.data)
bm.verts.ensure_lookup_table()
bm.faces.ensure_lookup_table()

# Select specific vertices
for v in bm.verts:
    v.select = v.co.z > 0.5

# Select faces by area
for f in bm.faces:
    f.select = f.calc_area() < 0.01

bm.select_flush_mode()
bmesh.update_edit_mesh(obj.data)
```

## Join and Separate Meshes

```python
import bpy

# Join: select all objects to join, set active
bpy.ops.object.select_all(action='DESELECT')
for name in ["Part1", "Part2", "Part3"]:
    bpy.data.objects[name].select_set(True)
bpy.context.view_layer.objects.active = bpy.data.objects["Part1"]
bpy.ops.object.join()

# Separate by loose parts
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.separate(type='LOOSE')
bpy.ops.object.mode_set(mode='OBJECT')
```

## BMesh Operations

```python
import bpy
import bmesh

obj = bpy.context.active_object
mesh = obj.data

bm = bmesh.new()
bm.from_mesh(mesh)

# Extrude faces
faces = [f for f in bm.faces if f.select]
result = bmesh.ops.extrude_face_region(bm, geom=faces)
verts = [e for e in result['geom'] if isinstance(e, bmesh.types.BMVert)]
bmesh.ops.translate(bm, vec=(0, 0, 1.0), verts=verts)

# Subdivide
bmesh.ops.subdivide_edges(bm, edges=bm.edges, cuts=2)

# Remove doubles (merge by distance)
bmesh.ops.remove_doubles(bm, verts=bm.verts, dist=0.0001)

bm.to_mesh(mesh)
bm.free()
mesh.update()
```

## UV Operations

**BREAKING**: UV selection is now shared between all UV maps. Per-UV-map selection properties removed.

```python
import bpy
import bmesh

obj = bpy.context.active_object
bpy.ops.object.mode_set(mode='EDIT')
bm = bmesh.from_edit_mesh(obj.data)

# Access UV layer
uv_layer = bm.loops.layers.uv.active

# Read UV coordinates
for face in bm.faces:
    for loop in face.loops:
        uv = loop[uv_layer].uv
        print(f"UV: {uv.x}, {uv.y}")

# UV selection (5.0 API — shared across all UV maps)
# Use BMLoop.uv_select_vert, BMLoop.uv_select_edge
for face in bm.faces:
    for loop in face.loops:
        loop.uv_select_vert = True  # New 5.0 API

bmesh.update_edit_mesh(obj.data)
```

**Old API (removed)**:
- `MeshUVLoopLayer.vertex_selection` → use `mesh.uv_select_vert` attribute
- `MeshUVLoopLayer.edge_selection` → use `mesh.uv_select_edge` attribute
- `BMLoopUV.select` → use `BMLoop.uv_select_vert`
- `BMLoopUV.select_edge` → use `BMLoop.uv_select_edge`

## STL Export Preparation

```python
import bpy

obj = bpy.context.active_object

# Apply all modifiers for a clean export
bpy.context.view_layer.objects.active = obj
for mod in obj.modifiers:
    bpy.ops.object.modifier_apply(modifier=mod.name)

# Triangulate (STL requires triangles)
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.mesh.quads_convert_to_tris()
bpy.ops.object.mode_set(mode='OBJECT')

# Check normals
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.normals_make_consistent(inside=False)
bpy.ops.object.mode_set(mode='OBJECT')
```

## Freestyle Attributes

**BREAKING**: Freestyle marks are now generic boolean attributes.

```python
import bpy

mesh = bpy.context.active_object.data

# Old way (removed): mesh.edges[0].use_freestyle_mark
# New way: use attribute API
if "freestyle_edge" not in mesh.attributes:
    mesh.attributes.new(name="freestyle_edge", type='BOOLEAN', domain='EDGE')

attr = mesh.attributes["freestyle_edge"]
# Set values via attr.data[i].value
```

## Common Pitfalls

1. **Boolean solver**: `'FAST'` → `'FLOAT'`. Using `'FAST'` raises an error.
2. **UV selection**: Shared across all UV maps now. Per-map selection data lost on file load.
3. **UV pin property**: No longer auto-creates attributes — call `_ensure()` explicitly.
4. **mathutils Vector**: Now float32, not float64. May affect precision-sensitive mesh operations.
5. **Freestyle marks**: `use_freestyle_mark` removed. Use `freestyle_edge`/`freestyle_face` attributes.
