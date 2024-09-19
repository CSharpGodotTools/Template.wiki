## Tips
> [!TIP]
> To run code just before the game exits, you can subscribe to the `OnQuit` event.
> ```cs
> // This is an async function because you way want to await certain processes before the game exists
> Global.Services.Get<Global>().OnQuit += async () =>
> {
>     // Execute your code here
>     await Task.FromResult(1);
> }
> ```