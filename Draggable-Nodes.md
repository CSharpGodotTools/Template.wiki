Simply add the `[Draggable]` attribute to any Node2D or Control node and it will become draggable in-game.

The attribute has 2 params you can specify. For example `[Draggable(DragType.Hold, DragConstraints.Vertical)]`

To do something when the dragged node has been released hook into the `Draggable.DragReleased` event. For example

```cs
Draggable.DragReleased += node =>
{
    if (node is Player player)
    {
        player.QueueFree();
    }
}
```