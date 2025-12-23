Tweening has never been so easy!!! 🦄
```cs
new NodeTween(colorRect)
    .SetParallel()
    .Animate("scale", Vector2.One * 2, 2).Elastic()
    .Animate("color", Colors.Green, 2).Sine().EaseIn()
    .Animate("rotation", Mathf.Pi, 2).Elastic().EaseOut();

NodeTweenProp tween = new NodeTweenProp(colorRect, "color")
    .Animate(Colors.Red, 0.5).Sine().EaseIn()
    .Parallel().Animate(Colors.Green, 0.5).Sine().EaseOut()
    .Callback(() => GD.Print("Finished!"))
    .Loop();

tween.Stop();
```

> [!TIP]
> Prefer strongly typed names over strings? Instead of typing for example `"scale"` do `Control.PropertyName.Scale`