> [!IMPORTANT]
> `Game.LoadPrefab<T>` has been replaced with [`[OnInstantiate]`](https://github.com/Cat-Lips/GodotSharp.SourceGenerators?tab=readme-ov-file#oninstantiate) made by [Cat-Lips](https://github.com/Cat-Lips). This requires all scene root scripts to be right next to the `.tscn` files with the same script name as the scene name. For example `UIOptions.cs` would be right next to `UIOptions.tscn`.

The source generator dynamically generates enums for various resource file paths. These enums are updated upon each project build. This enables efficient and type-safe access to resources within your codebase. Below is a structured overview of the file paths and their corresponding enums:

- **Prefab Resources**:
  - **Search Path**: `**\Prefabs\**\*.tscn`
  - **Associated Enum**: `Prefab`

- **Scene Resources**:
  - **Search Path**: `Scenes\**\*.tscn`
  - **Associated Enum**: `Scene`

**Example Usage**

```cs
// Switching to a specific scene
Game.SwitchScene(Scene.UICredits);
Game.SwitchScene(Prefab.UIOptions);

// Loading a prefab
Game.LoadPrefab<Player>(Prefab.Player);
```

This approach not only enhances readability but also ensures that resource paths are managed consistently and efficiently throughout the project.

> [!TIP]
> Have a look at how to use [`[SceneTree]`](https://github.com/Cat-Lips/GodotSharp.SourceGenerators?tab=readme-ov-file#scenetree) made by [Cat-Lips](https://github.com/Cat-Lips)