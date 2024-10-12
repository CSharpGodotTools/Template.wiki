## Setup VS2022
1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)
2. In Godot `Editor > Editor Settings`, search for "external editor", `Dotnet > Editor`, set `External Editor` to `Visual Studio`
3. Click on any script in Godot to open the Godot project in VS2022

I recommend installing the [Doki Theme](https://marketplace.visualstudio.com/items?itemName=unthrottled.dokithemevisualstudio). There are so many good color themes here, don't let the previews on their page throw you off.

If you are running into an annoying problem with VS2022, have a look at [[this|VS2022-Issues-and-Solutions]].

## Setup Debugging (optional but highly recommended)
1. Navigate to `Debug > Template Debug Properties`
2. Delete the only profile there
3. Create a new "Executable" profile
4. Set the executable path to where Godot_v4.3-stable_mono_win64.exe is located
5. Set the working directory to '.' without the ''
6. Click the green arrow "Profile 1" to launch the game with debugging enabled
