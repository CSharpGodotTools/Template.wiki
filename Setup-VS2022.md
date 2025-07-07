## Setup VS2022
1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)
2. In Godot `Editor > Editor Settings`
3. Search for "external editor"
4. Go to `Dotnet > Editor` and set `External Editor` to `Visual Studio`
5. Double click on any script in the game engine to open that script in VS2022

## Setup Debugging
1. In VS2022, navigate to `Debug > Template Debug Properties`
2. Delete the only profile there
3. Create a new "Executable" profile
4. Set the executable path to where Godot_v4.3-stable_mono_win64.exe is located
5. Set the working directory to '.' without the ''
6. Set a breakpoint somewhere where you want the code to pause
7. Click the green arrow "Profile 1" to launch the game with debugging enabled

## Color Themes (Optional)
Install [ClaudiaIDE](https://marketplace.visualstudio.com/items?itemName=kbuchi.ClaudiaIDE) for custom background and I personally use [Tokyo Night Dark Enhanced](https://marketplace.visualstudio.com/items?itemName=Venage5603.Tokyo-Night-Dark-Enhanced-VS).

You can get your IDE to look like this for example.

![image](https://github.com/user-attachments/assets/df26b543-4163-43d9-8932-f0b5f68763dc)

If you are running into an annoying problem with VS2022, see if it is mentioned in [[this|VS2022-Issues-and-Solutions]].
