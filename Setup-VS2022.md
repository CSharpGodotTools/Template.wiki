## Setup VS2022
1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)
2. ~~Install the [Godot Support Extension](https://github.com/godotengine/godot-csharp-visualstudio/releases)~~ (apparently this is not needed and causes issues, see [here](https://github.com/ValksGodotTools/Template/wiki/VS2022-Issues-and-Solutions#issue-2-method-colors-flash-white-and-blue-while-scrolling))
3. In Godot `Editor > Editor Settings`, search for "external editor", `Dotnet > Editor`, set `External Editor` to `Visual Studio`
4. Click on any script in Godot to open the Godot project in VS2022 (make sure you open `Template.sln` before doing this)

[[Fixes to common problems encountered in VS2022|VS2022-Issues-and-Solutions]]

## Setup Debugging (optional but highly recommended)
1. Navigate to `Debug > Template Debug Properties`
2. Delete the only profile there
3. Create a new "Executable" profile
4. Set the executable path to where Godot_v4.3-stable_mono_win64.exe is located
5. Set the working directory to '.' without the ''
6. Click the green arrow "Profile 1" to launch the game with debugging enabled
