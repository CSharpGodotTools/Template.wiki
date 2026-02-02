All multiplayer wiki pages including this one are WIP.

https://github.com/user-attachments/assets/964ced37-4a20-4de8-87ee-550fe5ecb561  

> [!IMPORTANT]
> If you are running Mac or Linux you may need a [[Custom ENet Build|Custom-ENet-Builds]]

> [!NOTE]
> Each packet comes with a small overhead, either 1 or 2 bytes, depending on configured reliability and a one-byte opcode to identify its purpose. Everything else in the packet is strictly the data we send.

First familiarize yourself with how to create your own [packets](Packets).

Create a `GameClient` script with something like this.
```cs
public partial class GameClient : GodotClient
{
    public GameClient()
    {
        RegisterPacketHandler<SPacketHello>(packet => Log(packet.Message)); // or do something else with packet.Message
    }

    protected override void OnConnect(Event netEvent)
    {
        Send(new CPacketPlayerInfo()
        {
            Username = "Valk",
            Position = new Vector2(100, 100)
        });
    }
}
```

Create a `GameServer` script with something like this. `PlayerSystems` is too big to show here but all it is doing is populating the `Players` dictionary when a `CPacketPlayerInfo` packet is received.
```cs
public partial class GameServer : GodotServer
{
    public Dictionary<uint, Player> Players { get; } = [];

    private PlayerSystems _playerSystems;

    public GameServer()
    {
        _playerSystems = new PlayerSystems(this);

        RegisterPacketHandler<CPacketPlayerInfo>(_playerSystems.OnPlayerInfo);
    }

    protected override void OnPeerDisconnect(Event netEvent)
    {
        _playerSystems.OnPlayerDisconnect(netEvent);
    }
}
```

Create a script that extends from `NetControlPanelLow<GameClient, GameServer>`. Attach this script to a UI node in your scene and supply all the exposed export nodes. For example you need a `LineEdit` for the IP and a `Button` to start the server.
```cs
public partial class NetControlPanel : NetControlPanelLow<GameClient, GameServer>
{
    protected override ENetOptions Options { get; set; } = new()
    {
        PrintPacketByteSize = true,
        PrintPacketData = true,
        PrintPacketReceived = true,
        PrintPacketSent = true
    };
}
```

<img width="422" height="225" alt="image" src="https://github.com/user-attachments/assets/0b5276c3-2082-466c-9dc7-5faf9f3f70da" />

Enabling the print packet options can be very useful.

<img width="462" height="192" alt="image" src="https://github.com/user-attachments/assets/8cf2e996-f065-4fe0-b3a9-0c7f79c699a8" />

You now have everything you need to develop your multiplayer.

Also see [common mistakes](Netcode-Common-Mistakes).

Example netcode has been provided in `res://Framework/GodotUtils/Netcode/Sandbox/TopDown/World.tscn`