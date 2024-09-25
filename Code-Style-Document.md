### C# Coding Guidelines

#### General Guidelines
- Follow SRP and DRY principles
- Separation of Concerns
- Avoid over engineering code
- Use Encapsulation
- Prefer Composition over Inheritance
- Think Abstraction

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
- **var Keyword:** Do not use ever.
- **C# Delegate Events:** Always use over Godot signals.
- **Explicit Private Modifiers:** Always specify `private`.

#### Commit Practices
- **Commit Separation:** Separate large indentation changes.