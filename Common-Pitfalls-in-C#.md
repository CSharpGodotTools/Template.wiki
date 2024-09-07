# Common Pitfalls in C#

## Not Capturing a Variable in a Lambda Expression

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