## Setup Visual Studio
1. Install [Visual Studio](https://visualstudio.microsoft.com/vs/)
2. In Godot `Editor > Editor Settings`
3. Search for "external editor"
4. Go to `Dotnet > Editor` and set `External Editor` to `Visual Studio`
5. Double click on any script in the game engine to open that script in Visual Studio

## Setup Debugging
1. In Visual Studio, navigate to `Debug > Template Debug Properties`
2. Delete the only profile there
3. Create a new "Executable" profile
4. Set the executable path to where Godot_v4.3-stable_mono_win64.exe is located
5. Set the working directory to '.' without the ''
6. Set a breakpoint somewhere where you want the code to pause
7. Click the green arrow "Profile 1" to launch the game with debugging enabled
8. Optionally add `--scene` path to the scene you want to launch from

<img width="735" height="369" alt="image" src="https://github.com/user-attachments/assets/5e6f7af5-56f2-40d8-b5b6-c436b7bcc2eb" />

If you are having an issue, see if it is mentioned [[here|VS2022-Issues-and-Solutions]].

## Tips
Prevent VS from Adding `throw new NotImplementedException()` on Auto Properties

To make Visual Studio generate auto-properties (e.g., `public string Prop { get; set; }`) instead of throwing exceptions when implementing abstract members:

1. Go to **Tools > Options > Text Editor > C# > Advanced**.
2. Under **Implement Interface or Abstract Class**, check **Prefer auto properties**.
3. Click **OK**.

This only affects code generated via **Quick Actions** or **Implement Interface/Abstract Class** commands.

## Color Themes (Optional)
Custom background can be achieved with [ClaudiaIDE](https://marketplace.visualstudio.com/items?itemName=kbuchi.ClaudiaIDE) and then install a [color theme](https://marketplace.visualstudio.com/search?target=VS&category=Tools&cost=free&vsVersion=vs2022&subCategory=Themes&sortBy=PublishedDate).

You can get your IDE to look like this for example.

![image](https://github.com/user-attachments/assets/df26b543-4163-43d9-8932-f0b5f68763dc)
