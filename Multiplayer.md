This page is WIP.

https://github.com/user-attachments/assets/964ced37-4a20-4de8-87ee-550fe5ecb561  

> [!IMPORTANT]
> If you are running Mac or Linux you may need a [[Custom ENet Build|Custom-ENet-Builds]]

> [!NOTE]
> Each packet comes with a small overhead, either 1 or 2 bytes, depending on configured reliability and a one-byte opcode to identify its purpose. Everything else in the packet is strictly the data we send.

Example netcode has been provided in `res://Framework/GodotUtils/Netcode/Sandbox/TopDown/World.tscn`