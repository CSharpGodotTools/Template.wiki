## Setup
1. Open up `.runsettings` in the root of the project and change the `GODOT_BIN` path to point to your Godot executable. 
2. In Visual Studio, go to `Test > Configure Run Settings` and browse to and select the `.runsettings` file.
3. Restart Visual Studio.
4. Click on `Test > Test Explorer` and you should be able to run all tests.

> [!NOTE]
> If you want to use `dotnet test` you will have to add `GODOT_BIN` as a new environment variable.

> [!NOTE]
> I was unable to get VSCode testing UI to work due to issues with installing the recommended C# Dev Kit v1.5.12 pre-release.