If you are running on an OS without a build for your platform (such as Apple ARM), you
may need to provide your own build of `ENet-CSharp`. To do so, follow the build instructions
[here](https://github.com/nxrighthere/ENet-CSharp), and place the resulting `ENet-CSharp.dll`
and `.so` or `.dylib` in the games root directory.

If you do not care about multiplayer and enet is causing nothing but trouble for you, you can manually remove enet from the csproj file and delete the entire netcode folder in GodotUtils. Just keep removing files until the project no longer compiles with errors. I may create a guide for uninstalling enet if it gets requested.