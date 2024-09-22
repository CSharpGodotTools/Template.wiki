> [!IMPORTANT]
> `Game.LoadPrefab<T>` has been replaced with [`[OnInstantiate]`](https://github.com/Cat-Lips/GodotSharp.SourceGenerators?tab=readme-ov-file#oninstantiate) made by [Cat-Lips](https://github.com/Cat-Lips). This requires all scene root scripts to be right next to the `.tscn` files with the same script name as the scene name. For example `UIOptions.cs` would be right next to `UIOptions.tscn`.

### Switching Scenes
Any `.tscn` files placed in the following paths will be added to `Prefab` and `Scene` classes.

- **Prefab Resources**:
  - **Search Path**: `res://**/Prefabs/**/*.tscn`
  - **Associated Class**: `Prefab`

- **Scene Resources**:
  - **Search Path**: `res://Scenes/**/*.tscn`
  - **Associated Class**: `Scene`

**Example Usage**

```cs
Game.SwitchScene(Scene.UICredits);
Game.SwitchScene(Prefab.UIOptions);
```

> [!TIP]
> Have a look at how to use [`[SceneTree]`](https://github.com/Cat-Lips/GodotSharp.SourceGenerators?tab=readme-ov-file#scenetree) made by [Cat-Lips](https://github.com/Cat-Lips)