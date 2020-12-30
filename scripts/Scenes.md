<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Scenes

**Extends:** [Node](../Node)

## Description

Scene manager.
When the loading of a new scene is completed, it calls
two methods on the new loaded scene (if they are defined):
1. `pre_start(params)`: called as soon as the scene is loaded in memory.
  It passes the `params` object received by
  `Game.change_scene(new_scene, params)`.
2. `start()`: called when the scene transition is finished and when the
 gameplay input is unlocked

## Constants Descriptions

### fallback\_scene

```gdscript
const fallback_scene: String = "res://scenes/menu/menu.tscn"
```

Fallback scene loaded if you try to load a scene contained in `scenes_denylist`.

### minimum\_transition\_duration

```gdscript
const minimum_transition_duration: int = 350
```

ms

### scenes\_denylist

```gdscript
const scenes_denylist: Array = ["res://scenes/main.tscn"]
```

Scenes which are prevented to be loaded.
Eg: if you try to call Game.change_scene("res://scenes/main.tscn")
the scene manager will load `fallback_scene` instead.

## Property Descriptions

### main

```gdscript
var main
```

Reference to the Main node, set by main.tscn

## Signals

- signal change_started(): 
- signal change_finished(): 
