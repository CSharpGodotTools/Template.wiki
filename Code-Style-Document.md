If the following looks overwhelming to you, you can ignore it, I will try my best to refactor your PRs to conform to these standards.

### Principles
Please familiarize yourself with these principles.
- [Single Responsibility Principle (SRP)](https://en.wikipedia.org/wiki/Single-responsibility_principle)
- [Don't Repeat Yourself (DRY)](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
- [You Aren't Gonna Need It (YAGNI)](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)
- [Separation of Concerns (SoC)](https://en.wikipedia.org/wiki/Separation_of_concerns)

### General Guidelines
- Create Context classes for methods with more than 2 parameters
- Favor [Composition](https://en.wikipedia.org/wiki/Object_composition) over [Inheritance](https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming))
- Create Abstract classes where needed to adhere to DRY principle
- Hide what others should not see with [Encapsulation](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming))

### Formatting
- **Indentation:** 4 spaces.
- **Curly Braces:** Always expand.
- **Using Directives:** Above namespace.

### Naming
- **PascalCase:** Types, methods, properties, constants, events.
- **camelCase:** Private fields, local variables, method args.
- **Prefixes:** `On` for events, `Set` for set methods, `Get` for get methods

### Language Features
- **Static Functions:** Use when possible.
- **CallDeferred():** Avoid if alternatives exist.
- **var Keyword:** Never use.
- **C# Delegate Events:** Always use over Godot signals.
- **Explicit Private Modifiers:** Always specify `private`.