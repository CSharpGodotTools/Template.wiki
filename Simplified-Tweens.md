Tweening has never been so easy!!! 🦄
```cs
new NodeTween(colorRect)
    .Animate("scale", Vector2.One * 2, 2).Elastic()
    .Animate("color", Colors.Green, 2).Sine()
    .Animate("rotation", Mathf.Pi, 2).Bounce()
    .Callback(() => GD.Print("Finished!"));

NodeTweenProp tween = new NodeTweenProp(colorRect, "color")
    .Animate(Colors.Red,   0.5).Expo().EaseIn()
    .Animate(Colors.Green, 0.5).Quad().EaseOut()
    .Animate(Colors.Blue,  0.5).Spring().EaseInOut()
    .Loop();

tween.Stop();
```

> [!TIP]
> Prefer strongly typed names over strings? Instead of typing for example `"scale"` do `Control.PropertyName.Scale`