Service attribute is only valid on scripts that extend from Node.

## Example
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