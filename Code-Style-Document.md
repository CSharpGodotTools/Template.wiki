> [!NOTE]
> **If the following looks overwhelming to you, you can ignore it**, I will refactor your pull request to align with this style. And this style may be out of date because I'm always changing it!

> [!IMPORTANT]
> Please set your editor to use 4 spaces and LF line endings or git diffs will be very hard to read.

### Formatting
- **Indentation:** 4 spaces.  
- **Line Endings:** LF.  
- **Curly Braces:** Always expand unless it's just `return;` or something short like this.
- **Using Directives:** Above namespace.  

<details>
<summary>Code Examples</summary>

```cs
// bad
public void Init(){
  if(_disabled)
  {
    return;
  }

  for(int x;x<3;x++){ GD.Print(x);} // Never inline blocks like this
}

// good
public void Init()
{
    if (_disabled)
        return; // Not much text between _disabled and return so removing {} is okay

    for (int x; x < 3; x++) // A little bit more text here so we use {}
    {
        GD.Print(x);
    }
}
```

</details>

### Naming
- **Naming:** Prefer `PlayerHealthComponent` over `ComponentPlayerHealth` (should always read line an English sentence)
- **PascalCase:** Types, methods, properties, constants, events, protected fields.
- **camelCase:** Private fields, local variables, method args.
- **Private fields:** Always prefix with an underscore.
- **Events:** Avoid prefixing events with `On` as subscribers should use this instead.

<details>
<summary>Code Examples</summary>

```cs
private const int FPS_MAX; // hard to read
private const int FPSMax;  // hard to read
private const int FpsMax;  // good
```

```cs
public event Action OnDeactivated; // can no longer use On prefix in subscribers, avoid
public event Action Deactivated;   // good
```

</details>

### Language Features
- **var:** Never use unless the type is more than 30 characters (which is quite long!)
- **new():** Use where you can.
- **C# Events:** Always use over Godot signals.
- **Explicit Private Modifiers:** Always specify `private`.  
- **File Scoped Namespaces:** Always use.
- **#region #endregion:** Use comment headers instead.

<details>
<summary>Code Examples</summary>

```cs
// bad
namespace Template 
{
    // Code
}

// good
namespace Template;

// Code
```

```cs
// Avoid completely
[Signal] public delegate void Deactivated();

// Good
public event Action Deactivated;
```

```cs
// Outside functions
int health; // easy to mistake this for a local member
private int _health; // good

// Inside functions
int health; // good
```

```cs
var health = 100; // bad
int health = 100; // good

// Absurdly long type, this looks awful
foreach (KeyValuePair<Dictionary<int, List<string>>, List<Dictionary<int, int>>> kvp in abomination)

// Clean
foreach (var kvp in abomination)
```

</details>

### Static
- **Public Functions:** Only use for singletons, otherwise avoid if possible.
- **Private Functions:** Use when possible.
- **Events:** Never use unless you set them to `null` in `_TreeExit()` or `Dispose()`. Improper use can lead to [random engine crashes](https://github.com/CSharpGodotTools/Template/issues/160).

### Order of Code Structure
Godot exports being at the top of the script and private static functions near the bottom. **Do not worry too much about this.**

1. Godot Exports
2. Events
3. Properties
4. Fields
5. Godot Overrides
6. Public Functions
7. Private Functions
8. Private Static Functions
9. Classes and Enums

<details>
<summary>Code Examples</summary>

```cs
namespace Template;

public partial class EntityHealthComponent : Node
{
    // Exports
    [Export] private int _health;

    // Events
    public event Action<int> HealthChanged;

    // Properties
    public int Health { get; private set; }

    // Fields
    private int _shield;

    // Godot Overrides
    public override void _Ready()
    {
        Setup();
    }

    // Public Functions
    public void SetHealth(int health)
    {
        _health = health;
    }

    // Private Functions
    private void Setup()
    {
        // ...
    }

    // Private Static Functions
    private static void CalculateDamage(int damage, int health)
    {
        // ...
    }

    // Private Classes and Enums
    private class HealthManager
    {
        // ...
    }
}

// Small Public Classes
public class DamageModifier 
{
    // ...
}

// Public Enums
public enum HealthType 
{
    // ...
}
```

</details>

### Principles
Some coding principles you can look at if you want. Following them helped me become a better programmer.
- [Composition](https://www.youtube.com/watch?v=74y6zWZfQKk) 
- [Don't Repeat Yourself (DRY)](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
- [Encapsulation](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming))
- [Separation of Concerns (SoC)](https://en.wikipedia.org/wiki/Separation_of_concerns)
- [Single Responsibility Principle (SRP)](https://en.wikipedia.org/wiki/Single-responsibility_principle)
- [You Aren't Gonna Need It (YAGNI)](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)