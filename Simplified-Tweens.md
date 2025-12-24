Tweening has never been so easy!!! 🦄
```cs
// Node tween
new NodeTween(colorRect)
    .Animate("position", new Vector(100, 300), 2.5);

// Node2D tween
new NodeTween2D(playerSprite)
    .AnimatePosition(new Vector2(100, 300), 2.5)
    .Animate("position", Vector2.Zero, 1.0);

// Control tween
new NodeTweenControl(colorRect)
    .AnimateScale(Vector2.One * 2, 2).Elastic()
    .AnimateColor(Colors.Green, 2).Sine()
    .AnimateRotation(Mathf.Pi, 2).Bounce()
    .Callback(() => GD.Print("Finished!"));

// Tween specific properties
NodeTweenProp tween = new NodeTweenProp(colorRect, "color")
    .Animate(Colors.Red,   0.5).Expo().EaseIn()
    .Animate(Colors.Green, 0.5).Quad().EaseOut()
    .Animate(Colors.Blue,  0.5).Spring().EaseInOut()
    .Loop();

tween.Stop();
```

> [!TIP]
> Prefer strongly typed names over strings? Instead of typing for example `"scale"` do `Control.PropertyName.Scale`