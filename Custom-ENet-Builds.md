If you are running on an OS without a build for your platform (such as Apple ARM), you
may need to provide your own build of `ENet-CSharp`. To do so, follow the build instructions
[here](https://github.com/nxrighthere/ENet-CSharp), and place the resulting `ENet-CSharp.dll`
and `.so` or `.dylib` in the games root directory.

If you do not care about multiplayer and want it completely disabled so you do not have to worry about any ENet dependencies then simply remove the `NETCODE_ENABLED` constant from the `.csproj`.