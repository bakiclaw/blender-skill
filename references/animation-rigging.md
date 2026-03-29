# Blender 5.0: Animation & Rigging Reference

## Legacy Action API — REMOVED in 5.0

The legacy `action.fcurves`, `action.groups`, and `action.id_root` properties are fully removed.
All animation code must use the slotted Action API introduced in Blender 4.4.

## Creating Keyframes (Simple Way)

The simplest approach still works — `keyframe_insert()` auto-creates all needed structures:

```python
import bpy

obj = bpy.data.objects["Cube"]

# This creates: Action, slot, layer, strip, channelbag, F-Curve
obj.location = (0, 0, 0)
obj.keyframe_insert("location", frame=1)

obj.location = (5, 0, 0)
obj.keyframe_insert("location", frame=50)

obj.location = (5, 5, 0)
obj.keyframe_insert("location", frame=100)
```

## Creating F-Curves with the Slotted Action API

```python
import bpy
from bpy_extras import anim_utils

# Create action
action = bpy.data.actions.new("MoveAction")

# Create slot for the target object
slot = action.slots.new(id_type='OBJECT', name="Cube")

# Assign action and slot to object
obj = bpy.data.objects["Cube"]
anim_data = obj.animation_data_create()
anim_data.action = action
anim_data.action_slot = slot

# Get or create channelbag (convenience function)
channelbag = anim_utils.action_ensure_channelbag_for_slot(action, slot)

# Create F-Curves
fc_x = channelbag.fcurves.new("location", index=0, group_name="Location")
fc_y = channelbag.fcurves.new("location", index=1, group_name="Location")
fc_z = channelbag.fcurves.new("location", index=2, group_name="Location")

# Add keyframes
fc_x.keyframe_points.insert(1, 0.0)
fc_x.keyframe_points.insert(50, 5.0)
```

## Finding and Ensuring F-Curves

```python
from bpy_extras import anim_utils

# Get existing channelbag (returns None if not found)
channelbag = anim_utils.action_get_channelbag_for_slot(action, slot)

if channelbag:
    # Find existing F-Curve
    fc = channelbag.fcurves.find("location", index=0)

    # Ensure F-Curve exists (find or create)
    fc = channelbag.fcurves.ensure("location", index=0, group_name="Location")
```

### Migration from Legacy API

```python
# OLD (BROKEN in 5.0):
# fcurve = action.fcurves.find("location", index=2)
# fcurve = action.fcurves.new("location", index=2, action_group="Name")

# NEW (5.0):
from bpy_extras import anim_utils

channelbag = anim_utils.action_get_channelbag_for_slot(action, slot)
fcurve = channelbag.fcurves.find("location", index=2)

channelbag = anim_utils.action_ensure_channelbag_for_slot(action, slot)
fcurve = channelbag.fcurves.new("location", index=2, group_name="Name")

# Note: parameter renamed: action_group → group_name
```

## Low-Level Action Structure

```python
import bpy

action = bpy.data.actions.new("DetailedAction")

# Create slot
slot = action.slots.new(id_type='OBJECT', name="Cube")
# slot.identifier is auto-generated, e.g., "OBCube"
# slot.target_id_type replaces old action.id_root

# Create layer and strip
layer = action.layers.new("AnimLayer")
strip = layer.strips.new(type='KEYFRAME')

# Get channelbag for this slot
channelbag = strip.channelbag(slot, ensure=True)

# Create F-Curves and groups on the channelbag
fcurve = channelbag.fcurves.new("location", index=0)
group = channelbag.groups.new("Object Transform")
fcurve.group = group

# Assign to object
obj = bpy.data.objects["Cube"]
anim_data = obj.animation_data_create()
anim_data.action = action
anim_data.action_slot = slot
```

## Convenience Function: Ensure F-Curve for Datablock

```python
import bpy

action = bpy.data.actions.new("QuickAction")
obj = bpy.data.objects["Cube"]
obj.animation_data_create().action = action

# Creates slot, layer, strip, channelbag, and F-Curve all at once
loc_x = action.fcurve_ensure_for_datablock(obj, "location", index=0)
loc_y = action.fcurve_ensure_for_datablock(obj, "location", index=1)
loc_z = action.fcurve_ensure_for_datablock(obj, "location", index=2)
```

## Bone Selection (5.0 Changes)

**BREAKING**: Bone selection state moved from `Bone` to `PoseBone` (pose/object mode) and `EditBone` (edit mode).

```python
import bpy

armature_obj = bpy.data.objects["Armature"]

# POSE/OBJECT MODE — use pose bones (5.0):
pose_bone = armature_obj.pose.bones["Arm_L"]
pose_bone.select = True  # New in 5.0

# Old (REMOVED):
# armature.bones["Arm_L"].select  — removed
# armature.bones["Arm_L"].select_head  — removed
# armature.bones["Arm_L"].select_tail  — removed

# EDIT MODE — use edit bones:
# bpy.ops.object.mode_set(mode='EDIT')
# edit_bone = armature_obj.data.edit_bones["Arm_L"]
# edit_bone.select = True       # unchanged
# edit_bone.select_head = True  # unchanged
# edit_bone.select_tail = True  # unchanged
```

## Bone Visibility (5.0 Changes)

**BREAKING**: `bone.hide` now only affects edit mode. Use `pose_bone.hide` for object/pose mode.

```python
import bpy

armature_obj = bpy.data.objects["Armature"]

# Hide bone in POSE/OBJECT mode (5.0):
armature_obj.pose.bones["IK_Target"].hide = True

# Hide bone in EDIT mode (unchanged):
# armature_obj.data.bones["IK_Target"].hide = True  # Now only for edit mode

# Old behavior: armature.bones[].hide affected object/pose mode
# New behavior: armature.bones[].hide affects EDIT mode only
```

## Armature and Pose Bone Basics

```python
import bpy
from mathutils import Euler

armature_obj = bpy.data.objects["Armature"]

# Enter pose mode
bpy.context.view_layer.objects.active = armature_obj
bpy.ops.object.mode_set(mode='POSE')

# Set bone transforms
bone = armature_obj.pose.bones["Forearm_L"]
bone.rotation_mode = 'XYZ'
bone.rotation_euler = Euler((0.5, 0, 0), 'XYZ')
bone.keyframe_insert("rotation_euler", frame=1)

# Copy Global Transform — now built into Blender (was addon)
# Operators: pose.copy_global_transform, pose.paste_global_transform
```

## Dope Sheet Action Access

**BREAKING**: `context.space_data.action` removed from Dope Sheet.

```python
import bpy

# OLD (REMOVED):
# action = bpy.context.space_data.action  # In Dope Sheet context

# NEW (5.0):
action = bpy.context.active_action
```

## NLA Strips with Slotted Actions

```python
import bpy

obj = bpy.data.objects["Cube"]
anim_data = obj.animation_data_create()

# Push action to NLA
track = anim_data.nla_tracks.new()
track.name = "WalkTrack"

action = bpy.data.actions["WalkAction"]
strip = track.strips.new("Walk", start=1, action=action)

# Slot assignment on NLA strips is auto-assigned
# But can be set explicitly:
# strip.action_slot = action.slots[0]
```

## Drivers (5.0 Change)

```python
import bpy

obj = bpy.data.objects["Cube"]

# Add driver
driver = obj.driver_add("location", 0).driver
driver.type = 'SCRIPTED'
driver.expression = "frame * 0.1"

# Note: creating drivers via Python now creates 2 keyframes
# instead of an F-Curve modifier (changed in 5.0)
```

## Listing Animated Data-Blocks

```python
import bpy

for action in bpy.data.actions:
    print(f"Action: {action.name}")
    for slot in action.slots:
        users = slot.users()
        if users:
            print(f"  Slot '{slot.name_display}' ({slot.identifier}) animates:")
            for db in users:
                print(f"    - {db!r}")
        else:
            print(f"  Slot '{slot.name_display}' is unused")
```

## Common Pitfalls

1. **`action.fcurves` removed**: Use `channelbag.fcurves` via slotted Action API.
2. **`action.groups` removed**: Use `channelbag.groups`.
3. **`action.id_root` removed**: Use `slot.target_id_type`.
4. **`action_group` param renamed**: Now `group_name` in `channelbag.fcurves.new()`.
5. **Bone selection moved**: `armature.bones[].select` removed. Use `pose.bones[].select` or `edit_bones[].select`.
6. **Bone visibility moved**: `armature.bones[].hide` now only affects edit mode. Use `pose.bones[].hide` for pose/object mode.
7. **Dope Sheet action**: `context.space_data.action` removed. Use `context.active_action`.
8. **`INSERTKEY_XYZ_TO_RGB`**: Fully removed.
9. **Copy Global Transform**: Now built-in, not an addon. Scripts checking for addon will break.
10. **Drivers**: Creating via Python now adds keyframes, not F-Curve modifier.
