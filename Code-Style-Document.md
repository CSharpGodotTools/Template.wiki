### C# Coding Guidelines

#### Formatting
- **Indentation:** 4 spaces.
- **Curly Braces:** Always expand.
- **Using Directives:** Above namespace.

#### Naming
- **PascalCase:** Types, methods, properties, constants, events.
- **camelCase:** Private fields, local variables, method args.
- **Prefixes:** Include `On` for events and `Set` for set methods and `Get` for get methods

#### Language Features
- **Static Functions:** Use when possible.
- **CallDeferred():** Avoid if alternatives exist.
- **var Keyword:** Use only for long type names.
- **C# Delegate Events:** Prefer over Godot signals.
- **Explicit Private Modifiers:** Always specify `private`.

#### Commit Practices
- **Commit Separation:** Separate large indentation changes.

---

### Example

```csharp
using System;

namespace MyNamespace;

public class MyClass
{
    public const int MyConstant = 10;
    public event Action<int> MyEvent;

    public void MyMethod(int myArgument)
    {
        int myLocalVariable = myArgument + 10;
        MyEvent?.Invoke(myLocalVariable);
    }

    private int _myPrivateField;

    private void PrivateMethod() { }
}
```

### Commit Example
- **Commit 1:** Indentation changes.
- **Commit 2:** Functional updates.