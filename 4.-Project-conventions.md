**godot-game-template** follows mostly the official [Godot Engine guidelines][l1]:

- `snake_case` lowercase names for files and folders
- `PascalCase` for node names

[l1]: https://docs.godotengine.org/en/stable/getting_started/workflow/project_setup/project_organization.html#style-guide

### Project structure

- `assets/`
  - Contains textures, sprites, sounds, music, fonts, ...
- `scenes/`  
  - Contains godot scenes (both reusable scenes and "game screen" scenes)
  - Scene folders can contain `.gd` scripts or resources used by the scene
- `resources/`
  - Contains [godot resources][l2] that are shared (or may be shared) by multiple scenes. Eg: font resource

I always found this project structure work fine for my projects, but it may be updated in the future 
to follow official Godot guideline about grouping assets with scenes.

[l2]: https://docs.godotengine.org/en/stable/classes/class_resource.html#class-resource

### Lower Case file names

This is recommended by Godot Engine documentation as well. It may seem a limitation, but it may save time later on development and publishing on multiple operating systems.

> Windows and recent macOS versions use case-insensitive filesystems by default, whereas Linux distributions use a case-sensitive filesystem by default. This can cause issues after exporting a project, since Godot's PCK virtual filesystem is case-sensitive. To avoid this, it's recommended to stick to snake_case naming for all files in the project (and lowercase characters in general).

Read more here: https://docs.godotengine.org/en/stable/getting_started/workflow/project_setup/project_organization.html#case-sensitivity

