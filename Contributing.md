## Setting Up Development Environment

### Prerequisites
- [Godot C#](https://godotengine.org/download)
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

### Setting Up Visual Studio 2022
1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)
2. Install the [Godot Support Extension](https://github.com/godotengine/godot-csharp-visualstudio/releases)
3. In Godot `Editor > Editor Settings`, search for "external editor", `Dotnet > Editor`, set `External Editor` to `Visual Studio`
4. Click on any script in Godot to open the Godot project in VS2022

#### Debugging
1. Navigate to `Debug > Template Debug Properties`
2. Delete the only profile there
3. Create a new "Executable" profile
4. Set the executable path to where Godot_v4.3-stable_mono_win64.exe is located
5. Set the working directory to '.' without the ''
6. Click the green arrow "Profile 1" to launch the game with debugging enabled

### Setting Up Visual Studio Code
1. Install [Visual Studio Code](https://code.visualstudio.com/)
2. In VSCode, under Extensions search and install the following
  - C# by Microsoft
  - C# Tools for Godot by Ignacio
3. Open the root project folder (not "GodotProject", the one above this) with `File > Open Folder`

#### Debugging
MISSING INFO: Need to add steps to setup debugging in VSCode. If you know how to do this please edit this page.

### Working with GitHub Desktop
1. Install [GitHub Desktop](https://desktop.github.com/)
2. In GitHub Desktop, `File > Clone repository > URL > https://github.com/ValksGodotTools/Template`
3. Go to `Current Branch` > `New Branch`, name your branch and click `Create Branch`
4. Make changes to the project
5. Click `Commit to [branch-name]` and then `Push origin` to push your changes
6. Create a new pull request through the GitHub website to merge your branch into the main branch

## 🛠️ Development Guidelines

- **Coding Standards**: Follow the existing coding style and conventions used in the project. Refer to the [Coding Standards](https://github.com/ValksGodotTools/Template/wiki/Code-Style-Document) document if unsure.
  
- **Testing**: Ensure your changes do not break existing functionality.

- **Assets**: All contributed assets should be under the CC0 license.

## 📚 Resources

- [Godot C# Documentation](https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/index.html)
- [ENet-CSharp Documentation](https://github.com/nxrighthere/ENet-CSharp?tab=readme-ov-file#api-reference)
- [Microsoft Learn - C#](https://learn.microsoft.com/en-us/dotnet/csharp/)
- [[Common Pitfalls in C# Programming|Common-Pitfalls-in-C#-Programming]]

## 🗣️ Communication

- Open an issue on the [Issues](https://github.com/ValksGodotTools/Template/issues) page if you find a bug or have a feature request
- If you have any questions you can contact me over Discord, my username is `valky5`

[![GitHub issues good first issue count](https://img.shields.io/github/issues-raw/ValksGodotTools/Template/good%20first%20issue?style=flat&labelColor=1a1a1a&color=0099ff&label=Good%20First%20Issues)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) 
[![GitHub issues by-label](https://img.shields.io/github/issues/ValksGodotTools/Template/topic%3A%20topdown?style=flat&labelColor=1a1a1a&color=0099ff&label=Topic%3A%20Topdown)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22topic%3A%20topdown%22) 
[![GitHub issues by-label](https://img.shields.io/github/issues/ValksGodotTools/Template/topic%3A%20platformer?style=flat&labelColor=1a1a1a&color=0099ff&label=Topic%3A%20Platformer)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22topic%3A%20platformer%22) 
[![GitHub issues by-label](https://img.shields.io/github/issues/ValksGodotTools/Template/topic%3A%20fps?style=flat&labelColor=1a1a1a&color=0099ff&label=Topic%3A%20FPS)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22topic%3A%20fps%22) 
[![GitHub issues by-label](https://img.shields.io/github/issues/ValksGodotTools/Template/topic%3A%20mod%20loader?style=flat&labelColor=1a1a1a&color=0099ff&label=Topic%3A%20Mod%20Loader)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22topic%3A%20mod%20loader%22) 
[![GitHub issues by-label](https://img.shields.io/github/issues/ValksGodotTools/Template/topic%3A%20setup?style=flat&labelColor=1a1a1a&color=0099ff&label=Topic%3A%20Setup)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22topic%3A%20setup%22) 
[![GitHub issues by-label](https://img.shields.io/github/issues/ValksGodotTools/Template/topic%3A%20visualize?style=flat&labelColor=1a1a1a&color=0099ff&label=Topic%3A%20Visualize)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22topic%3A%20visualize%22) 
[![GitHub issues by-label](https://img.shields.io/github/issues/ValksGodotTools/Template/high%20priority?style=flat&labelColor=1a1a1a&color=0099ff&label=High%20Priority)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22high%20priority%22) 
[![GitHub issues by-label](https://img.shields.io/github/issues/ValksGodotTools/Template/bug?style=flat&labelColor=1a1a1a&color=0099ff&label=Bug)](https://github.com/ValksGodotTools/Template/issues?q=is%3Aissue+is%3Aopen+label%3A%22bug%22) 