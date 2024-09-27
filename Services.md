Service attribute is only valid on scripts that extend from Node.

### Example 1
```cs
[Service(ServiceLifeTime.Scene)] // This service will get cleaned up on scene change
public partial class Vignette : ColorRect
{
    public void LightPulse() { ... }
}
```

```cs
Vignette vignette = Services.Get<Vignette>();
vignette.LightPulse();
```

### Example 2
```cs
[Service(ServiceLifeTime.Application)] // This service will stay alive forever
public partial class AudioManager : Node
{
    public void PlayMusic(AudioStream song) {...}
}
```

```cs
AudioManager audioManager = Services.Get<AudioManager>();
audioManager.PlayMusic(menuTheme);
```