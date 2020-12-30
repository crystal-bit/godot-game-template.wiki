# Game

**Extends:** [Node](../Node)

## Description

Game autoload. Use `Game` global variable as a shortcut to access
features.
Eg: `Game.change_scene("res://scenes/gameplay/gameplay.tscn)`
Handles also the main game architecture when playing
a specific scene.

## Property Descriptions

### main

```gdscript
var main: Main
```

## Method Descriptions

### change\_scene

```gdscript
func change_scene(new_scene, params)
```

### reparent\_node

```gdscript
func reparent_node(node: Node2D, new_parent, update_transform = true)
```

### get\_active\_scene

```gdscript
func get_active_scene() -> Node
```

