## 1. General Formatting

### 1.1 Indentation 🧱
- **Use 4 spaces** for indentation instead of tabs.

### 1.2 Curly Braces 🪢
- **Always expand curly braces** for blocks of code.

```csharp
if (condition)
{
    // Code here
}
```

### 1.3 Using Directives 📦
- **Place `using` directives above the file-scoped namespace declaration**.

```csharp
using System.IO;
using System.Reflection;

namespace MyNamespace;
```

## 2. Naming Conventions

### 2.1 PascalCase 🅿️
- **Use PascalCase** for namespaces, type names, and member-level identifiers (methods, properties, constants, events).

```csharp
namespace MyNamespace;

public class MyClass
{
    public const int MyConstant = 10;
    public event EventHandler MyEvent;
    public void MyMethod() { }
    public int MyProperty { get; set; }
}
```

### 2.2 camelCase 🐪
- **Use camelCase** for private fields, local variables, and method arguments.

```csharp
void MyMethod(int myArgument)
{
    int myLocalVariable = myArgument + 10;
}
```

## 3. Language Features

### 3.1 Static Functions 🛡️
- **Mark functions static when possible**.

```csharp
public static class MathUtils
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}
```

### 3.2 CallDeferred() ⏳
- **Only use `CallDeferred()` if there is no alternative**.

### 3.3 var Keyword 🔍
- **Use explicit types everywhere** except when the type name is extremely long.

### 3.4 C# Delegate Events 🎟️
- **Always use C# delegate events** over Godot signals.

```csharp
public partial class Player : Node
{
    public event Action<int> OnHealthChanged;

    public void ChangeHealth(int newHealth) => OnHealthChanged?.Invoke(newHealth);
}

public partial class Main : Node
{
    public override void _Ready()
    {
        Player player = GetNode<Player>("Player");
        player.OnHealthChanged += newHealth => GD.Print($"Health: {newHealth}");
        player.ChangeHealth(100);
    }
}
```

### 3.5 Explicit Private Modifiers 🔒
- **Always specify the `private` access modifier for fields and methods**.

```csharp
public class MyClass
{
    private int _myPrivateField;

    private void PrivateMethod()
    {
        
    }
}
```

## 4. Commit Practices

### 4.1 Commit Separation 🧩
- **Separate very large indentation commits** from more sophisticated commits.