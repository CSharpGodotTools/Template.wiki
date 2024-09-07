# Not Capturing a Variable in a Lambda Expression

When using lambda expressions, a common mistake is **not capturing the intended variable** within the lambda's scope. This can lead to unexpected behavior, especially when dealing with asynchronous operations or loops.

### Example

```csharp
Action actions = new List<Action>();

for (int i = 0; i < 5; i++)
{
    actions.Add(() => Console.WriteLine(i));
}

foreach (var action in actions)
{
    action();
}
```

#### Expected Output:
```
0
1
2
3
4
```

#### Actual Output:
```
5
5
5
5
5
```

### Explanation

- The variable `i` is shared across all iterations of the loop.
- When the lambda is executed, it captures the **current value** of `i`, which is `5` after the loop completes.

### Solution

To capture the variable correctly, use a local copy within the loop:

```csharp
for (int i = 0; i < 5; i++)
{
    int copy = i;
    actions.Add(() => Console.WriteLine(copy));
}
```

#### Correct Output:
```
0
1
2
3
4
```

### Key Takeaway

Always ensure that the variable you intend to capture is **explicitly copied** within the scope of the lambda to avoid unintended side effects.

# Misunderstanding Value Types and Reference Types

A common pitfall is **thinking that a value type is a reference type or vice versa**. This can lead to unexpected behavior, especially when dealing with mutable value types or immutable reference types.

### Value Types

**Value types** are types that directly contain their data. When you assign a value type to a variable, the variable holds the actual data. When you pass a value type to a method, a copy of the data is passed.

#### Common Value Types

- **Primitive Types**: `int`, `float`, `double`, `char`, `bool`, etc.
- **Structs**: Custom types defined using the `struct` keyword.

#### Example of Value Types

```csharp
int a = 10;
int b = a; // b is a copy of a
b = 20;    // changing b does not affect a

Console.WriteLine(a); // Output: 10
Console.WriteLine(b); // Output: 20
```

### Reference Types

**Reference types** are types that store a reference (or address) to the actual data. When you assign a reference type to a variable, the variable holds a reference to the data, not the data itself. When you pass a reference type to a method, a copy of the reference is passed, not the data.

#### Common Reference Types

- **Classes**: Custom types defined using the `class` keyword.
- **Arrays**: Even if the array contains value types, the array itself is a reference type.
- **Strings**: `string` is a reference type, although it has some value-type-like behavior (immutability).

#### Example of Reference Types

```csharp
class MyClass
{
    public int Value { get; set; }
}

MyClass obj1 = new MyClass { Value = 10 };
MyClass obj2 = obj1; // obj2 references the same object as obj1
obj2.Value = 20;    // changing obj2 affects obj1

Console.WriteLine(obj1.Value); // Output: 20
Console.WriteLine(obj2.Value); // Output: 20
```

### Key Takeaway

- **Value types** are copied by value.
- **Reference types** are copied by reference.
- Always be aware of whether you are dealing with a value type or a reference type to avoid unintended side effects.

By understanding these differences, you can write more predictable and maintainable code in C#.

### 4. Improper Use of `foreach` with Mutable Collections

**Description**: Modifying a collection while iterating over it using `foreach` can lead to `InvalidOperationException`. This happens because the collection's internal state is being altered during iteration.

**Solution**: Use a `for` loop if you need to modify the collection during iteration. Adjust the index after removal to ensure all elements are processed correctly.

### 5. Ignoring Thread Safety

**Description**: Failing to consider thread safety when writing multi-threaded code can lead to race conditions, data corruption, and other concurrency issues.

**Solution**: Use synchronization mechanisms like `lock` to ensure thread safety. Ensure that shared resources are accessed in a thread-safe manner to avoid race conditions.

### 6. Overusing Static Members

**Description**: Overusing static members can lead to tightly coupled, hard-to-test code. Static members are shared across all instances and can introduce hidden dependencies.

**Solution**: Use dependency injection to inject instances of classes, making the code more modular and testable. This approach promotes better separation of concerns and allows for easier unit testing.

7. Null Reference Exceptions

Description: Failing to check for null before accessing an object's members can lead to NullReferenceException. This is particularly common when dealing with reference types.

Solution: Always check for null before accessing members. This can be done using conditional statements or the null-conditional operator (?.) in C#.

8. Ignoring Exception Handling

    Description: Failing to handle exceptions properly can lead to unhandled exceptions, which can crash the application or leave it in an inconsistent state.

    Solution: Always use try-catch blocks to handle exceptions gracefully. Log the exceptions and provide meaningful error messages to the user.

9. Overusing Reflection

    Description: Overusing reflection can lead to performance issues and make the code harder to maintain. Reflection is powerful but can be slow and can obscure the intent of the code.

    Solution: Use reflection sparingly and only when necessary. Prefer compile-time checks and strongly-typed code over reflection-based solutions.