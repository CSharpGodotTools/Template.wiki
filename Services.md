Using the static keyword in `GameServer.cs` for all attributes may initially seem convenient for accessing game server properties across different parts of the code. However, this approach poses significant challenges. When the server restarts or transitions between scenes, static properties retain their values, causing inconsistencies.

Manually resetting each static property to address these issues is cumbersome and error-prone. This demonstrates the need for careful consideration when using static properties, as they can simplify initial development but complicate maintenance and scalability.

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