### Q: I'm encountering errors when I first load the project?
A: An internet connection is required when building the project for the **first** time.

### Q: No script is compiling?
A: In Godot > Editor > Editor Settings, search for "external" and make sure `Use External Editor` is enabled and `External Editor` is set to your IDE.

<img width="896" height="317" alt="image" src="https://github.com/user-attachments/assets/4cebcad1-848e-4a70-815b-5769350d5c0d" />
<img width="896" height="316" alt="image" src="https://github.com/user-attachments/assets/d84a5912-4ec5-4f35-999a-5994b96c19f4" />

Open up a script from Godot at least once so Godot has a chance to generate the proper assemblies otherwise you may see some missing types.

### Q: I do not see the setup dock?
A: You can add the setup dock back in `Editor > Editor Docks > Setup`.

<img width="598" height="367" alt="image" src="https://github.com/user-attachments/assets/b97c8d65-e5cd-4848-8861-371eb4c08bc8" />

### Q: The plugin failed to load on startup?
A: Build the game with the build icon
<img width="27" height="25" alt="image" src="https://github.com/user-attachments/assets/ecb5dba4-22d7-4bef-8e86-726908390318" /> and then go to project settings and enable the `Setup Plugin`.

<img width="602" height="212" alt="image" src="https://github.com/user-attachments/assets/8411cb31-7a15-4f16-a265-0ee28412f052" />

### Q: My issue isn't listed here?
A: Search for your issue in the repository's [issues](https://github.com/CSharpRedotTools/Template/issues). If it hasn't been reported yet, please open a new issue. You can also send me a message over Discord about it, my username is valky5.

### Q: Can I request a new feature?
A: Yes! As long as it is generally something that can be used across all games, create a new feature request in [issues](https://github.com/CSharpRedotTools/Template/issues).