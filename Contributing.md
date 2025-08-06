### Guidelines
Please have a look at the [Template's Coding Standards](https://github.com/ValksGodotTools/Template/wiki/Code-Style-Document).

Normally, when setting up a new project using Template, you would run the setup scene, which replaces the root namespace \_\_TEMPLATE\_\_ in various scripts with the game name you specify. However, since we are contributing directly to Template, we should avoid running this setup.

That said, if creating a separate project helps you develop features or contributions more effectively, you are welcome to use the setup process to generate a separate project for that purpose.

Keep in mind that GodotUtils is a separate submodule. This means you can work on GodotUtils from any project without needing to recreate or reconfigure the Template project. However, if you are making contributions to Template itself, you will need to manually copy your changes across both the Template repository and any separate project repository you are using.

Things that should not be modified by game developers belong in GodotUtils, while anything meant to be customized belongs in Template. GodotUtils is a separate submodule because this allows developers to fetch the latest GodotUtils updates without having to recreate the entire template every time.

### Prerequisites

In order to run the game you will need the latest [Godot C#](https://godotengine.org/) and [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) and maybe a [Custom Build of ENet](https://github.com/CSharpGodotTools/Template/wiki/Custom-ENet-Builds) if you're a Linux or Mac user.

### Setting up an IDE

Developers will need to setup an IDE, here are setup guides for [[Visual Studio 2022|Setup-VS2022]] (highly recommended) and [[Visual Studio Code|Configuring-VSCode]]. Please take the time to get familiar with [[GitHub Desktop App|Working-with-GitHub-Desktop]], it greatly simplifies interactions with git.

In Godot > Editor > Editor Settings, search for "external" and make sure `Use External Editor` is enabled and `External Editor` is set to your IDE.

<img width="896" height="317" alt="image" src="https://github.com/user-attachments/assets/4cebcad1-848e-4a70-815b-5769350d5c0d" />
<img width="896" height="316" alt="image" src="https://github.com/user-attachments/assets/d84a5912-4ec5-4f35-999a-5994b96c19f4" />

### Contact

If you have any questions you can send me a message over Discord, my username is `valky5`

### Resource Links
- [[General C# Tips|C#-Tips]]
- [[Pitfalls in C# Programming|Common-Pitfalls-in-C#-Programming]]
- [Godot C# Documentation](https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/index.html)
- [ENet-CSharp Documentation](https://github.com/nxrighthere/ENet-CSharp?tab=readme-ov-file#api-reference)
- [Microsoft Learn - C#](https://learn.microsoft.com/en-us/dotnet/csharp/)
