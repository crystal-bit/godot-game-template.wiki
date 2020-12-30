<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Main

**Extends:** [Node](../Node)

## Description

Handles scene transitions and other utilities such as input locking.

## Property Descriptions

### transitions

```gdscript
var transitions: Transition
```

### active\_scene\_container

```gdscript
var active_scene_container
```

### initial\_fade\_active

```gdscript
var initial_fade_active
```

### size

```gdscript
var size: Vector2
```

### scenes

```gdscript
var scenes: Scenes
```

## Method Descriptions

### change\_scene

```gdscript
func change_scene(new_scene, params)
```

### reparent\_node

```gdscript
func reparent_node(node: Node2D, new_parent, update_transform = false)
```

Reparent a node under a new parent.
Optionally updates the transform to mantain the current
position, scale and rotation values.

### get\_active\_scene

```gdscript
func get_active_scene() -> Node
```

