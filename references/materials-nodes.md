# Blender 5.0: Materials & Nodes Reference

## Creating a Material with Principled BSDF

In 5.0, `material.use_nodes = True` is deprecated and has no effect. Materials always have node trees.

```python
import bpy

# Create material — node tree is created automatically
mat = bpy.data.materials.new("MyMaterial")
# mat.use_nodes = True  # DEPRECATED — no longer needed, always True

# Get the Principled BSDF (auto-created with default node tree)
bsdf = mat.node_tree.nodes.get("Principled BSDF")

# Set properties
bsdf.inputs["Base Color"].default_value = (0.8, 0.1, 0.1, 1.0)
bsdf.inputs["Metallic"].default_value = 0.0
bsdf.inputs["Roughness"].default_value = 0.4

# Assign to object
obj = bpy.context.active_object
if obj.data.materials:
    obj.data.materials[0] = mat
else:
    obj.data.materials.append(mat)
```

## Creating a World with Nodes

```python
import bpy

# Create world — node tree auto-created
world = bpy.data.worlds.new("MyWorld")
# world.use_nodes = True  # DEPRECATED — no longer needed
bpy.context.scene.world = world

# Access the Background node
bg = world.node_tree.nodes.get("Background")
bg.inputs["Color"].default_value = (0.05, 0.05, 0.1, 1.0)
bg.inputs["Strength"].default_value = 1.0

# Add environment texture
env_tex = world.node_tree.nodes.new("ShaderNodeTexEnvironment")
env_tex.image = bpy.data.images.load("/path/to/hdri.exr")
world.node_tree.links.new(env_tex.outputs["Color"], bg.inputs["Color"])
```

## Compositor Node Tree (5.0 API)

**CRITICAL**: `scene.node_tree` is removed. Use `scene.compositing_node_group`.

```python
import bpy

scene = bpy.context.scene

# Create compositor node tree (new 5.0 way)
tree = bpy.data.node_groups.new("MyCompositing", "CompositorNodeTree")
scene.compositing_node_group = tree

# Add nodes
rlayers = tree.nodes.new(type="CompositorNodeRLayers")
output = tree.nodes.new(type="NodeGroupOutput")

# Set up output socket
tree.interface.new_socket(name="Image", in_out="OUTPUT", socket_type="NodeSocketColor")

# Link
tree.links.new(output.inputs["Image"], rlayers.outputs["Image"])

# Position nodes
rlayers.location = (-300, 0)
output.location = (300, 0)
```

**Old way (broken in 5.0)**:
```python
# scene.use_nodes = True  # DEPRECATED
# scene.node_tree.nodes[...]  # REMOVED — AttributeError
```

## Compositor Node Type Renames

Many `CompositorNode*` types are replaced by `ShaderNode*` equivalents:

```python
import bpy

tree = bpy.context.scene.compositing_node_group

# CORRECT (5.0):
math_node = tree.nodes.new("ShaderNodeMath")       # NOT CompositorNodeMath
gamma_node = tree.nodes.new("ShaderNodeGamma")      # NOT CompositorNodeGamma
mix_node = tree.nodes.new("ShaderNodeMix")           # NOT CompositorNodeMixRGB
curves_node = tree.nodes.new("ShaderNodeRGBCurve")  # NOT CompositorNodeRGBCurve
ramp_node = tree.nodes.new("ShaderNodeValToRGB")    # NOT CompositorNodeValToRGB
sep_node = tree.nodes.new("ShaderNodeSeparateColor") # NOT CompositorNodeSepRGBA
comb_node = tree.nodes.new("ShaderNodeCombineColor") # NOT CompositorNodeCombRGBA
```

Using old `CompositorNode*` names raises: `RuntimeError: Error: Node type CompositorNode* undefined`

## Compositor Node Options as Inputs

In 5.0, most compositor node options are exposed as socket inputs:

```python
# Old (4.x) — BROKEN:
# node.variation = 'CLASSIC'  # AttributeError

# New (5.0):
node.inputs['Variation'].default_value = 'CLASSIC'

# Always use input identifier, NOT index:
# node.inputs[2]  # DON'T — order may change
# node.inputs['Variation']  # DO
```

## File Output Node (Redesigned)

```python
import bpy

tree = bpy.context.scene.compositing_node_group
file_out = tree.nodes.new("CompositorNodeOutputFile")

# 5.0 API:
file_out.directory = "//renders/"
file_out.file_name = "output"

# Custom socket names:
file_out.file_output_items[0].name = "beauty_pass"

# Old API (REMOVED):
# file_out.base_path = "..."         # Use .directory
# file_out.file_slots[0].path = ""   # Use .file_output_items[0].name
```

## Adding Shader Nodes

```python
import bpy

mat = bpy.data.materials.new("ProceduralMat")
nodes = mat.node_tree.nodes
links = mat.node_tree.links

bsdf = nodes.get("Principled BSDF")

# Add noise texture
noise = nodes.new("ShaderNodeTexNoise")
noise.inputs["Scale"].default_value = 10.0
noise.inputs["Detail"].default_value = 5.0

# Add color ramp
ramp = nodes.new("ShaderNodeValToRGB")
ramp.color_ramp.elements[0].color = (0.1, 0.05, 0.02, 1)
ramp.color_ramp.elements[1].color = (0.8, 0.6, 0.3, 1)

# Connect: Noise → Ramp → BSDF
links.new(noise.outputs["Fac"], ramp.inputs["Fac"])
links.new(ramp.outputs["Color"], bsdf.inputs["Base Color"])
```

## Image Textures

```python
import bpy

mat = bpy.data.materials.new("TexturedMat")
nodes = mat.node_tree.nodes
links = mat.node_tree.links

bsdf = nodes.get("Principled BSDF")

# Add image texture
tex = nodes.new("ShaderNodeTexImage")
tex.image = bpy.data.images.load("/path/to/texture.png")

# Add texture coordinate and mapping
coord = nodes.new("ShaderNodeTexCoord")
mapping = nodes.new("ShaderNodeMapping")

links.new(coord.outputs["UV"], mapping.inputs["Vector"])
links.new(mapping.outputs["Vector"], tex.inputs["Vector"])
links.new(tex.outputs["Color"], bsdf.inputs["Base Color"])
```

## Scene Copy with Compositor

```python
import bpy

# In 5.0, scene.copy() does NOT copy the compositor node group
old_scene = bpy.data.scenes["Scene"]
new_scene = old_scene.copy()

# Must explicitly copy the node group
if old_scene.compositing_node_group:
    new_scene.compositing_node_group = old_scene.compositing_node_group.copy()
    # Update scene references in nodes
    for node in new_scene.compositing_node_group.nodes:
        if hasattr(node, 'scene') and node.scene == old_scene:
            node.scene = new_scene
```

## Working Color Space (New in 5.0)

```python
import bpy

# Check working space
ws = bpy.data.colorspace.working_space_interop_id
# Common values: 'lin_rec709_scene', 'lin_rec2020_scene', 'lin_ap1_scene'

# Convert colors for export (to Linear Rec.709)
from mathutils import Color
c = Color((0.8, 0.1, 0.1))
c_rec709 = c.from_scene_linear_to_rec709_linear()

# Convert colors on import (from Linear Rec.709)
c_scene = c.from_rec709_linear_to_scene_linear()
```

## Metallic Thin Film (New in 5.0)

Principled BSDF and Metallic BSDF now support thin film iridescence:

```python
import bpy

mat = bpy.data.materials.new("IridescentMetal")
bsdf = mat.node_tree.nodes.get("Principled BSDF")
bsdf.inputs["Metallic"].default_value = 1.0
bsdf.inputs["Thin Film Thickness"].default_value = 400.0  # nm
bsdf.inputs["Thin Film IOR"].default_value = 1.5
```

## Common Pitfalls

1. **`use_nodes` is deprecated**: Don't set it. Materials and worlds always have node trees in 5.0.
2. **`scene.node_tree` removed**: Use `scene.compositing_node_group`. Create manually.
3. **CompositorNode* types removed**: Use `ShaderNode*` equivalents. Hover node for Python ID.
4. **Node options are now inputs**: Access via `node.inputs['Name'].default_value`.
5. **File Output redesigned**: `base_path` → `directory`, `file_slots` → `file_output_items`.
6. **scene.copy()**: No longer copies compositor tree. Copy explicitly.
7. **Composite node removed**: Use `NodeGroupOutput` with Color socket.
8. **Point Density Texture removed**: Use Geometry Nodes (Mesh to Volume).
9. **Sky Texture inputs removed**: `sun_direction`, `turbidity`, `ground_albedo` gone.
