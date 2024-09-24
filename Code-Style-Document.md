### C# Coding Guidelines

#### Formatting
- **Indentation:** 4 spaces.
- **Curly Braces:** Always expand.
- **Using Directives:** Above namespace.

#### Naming
- **PascalCase:** Types, methods, properties, constants, events.
- **camelCase:** Private fields, local variables, method args.
- **Prefixes:** `On` for events, `Set` for set methods, `Get` for get methods

#### Language Features
- **Static Functions:** Use when possible.
- **CallDeferred():** Avoid if alternatives exist.
- **var Keyword:** Completely avoid the use of var in all scenarios.
- **C# Delegate Events:** Prefer over Godot signals.
- **Explicit Private Modifiers:** Always specify `private`.

#### Commit Practices
- **Commit Separation:** Separate large indentation changes.