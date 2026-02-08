## Setup
1. Open up `.runsettings` in the root of the project and change the `GODOT_BIN` path to point to your Godot executable. 
2. In Visual Studio, go to `Test > Configure Run Settings` and browse to and select the `.runsettings` file.
3. Restart Visual Studio.
4. Click on `Test > Test Explorer` and you should be able to run all tests.

<img width="846" height="200" alt="image" src="https://github.com/user-attachments/assets/b78d4e1c-e0d7-4c8a-b769-c5c73bcca798" />

> [!NOTE]
> If you want to use `dotnet test` you will have to add `GODOT_BIN` as a new environment variable.

> [!NOTE]
> I was unable to get VSCode testing UI to work due to issues with installing the recommended C# Dev Kit v1.5.12 pre-release.

## Testing
```cs
using GdUnit4;
using static GdUnit4.Assertions;

namespace Template.Setup.Testing;

[TestSuite]
public class Tests
{
    [TestCase]
    public void StringToLower()
    {
        AssertString("AbcD".ToLower()).IsEqual("abcd");
    }
}
```

## Relevant Links
https://github.com/godot-gdunit-labs/gdUnit4  
https://godot-gdunit-labs.github.io/gdUnit4/latest/csharp_project_setup/csharp-setup/  
https://github.com/godot-gdunit-labs/gdUnit4NetExamples/tree/master/Examples/Basics  
https://github.com/godot-gdunit-labs/gdUnit4NetExamples/tree/master/Examples/Advanced  
https://github.com/marketplace/actions/gdunit4-test-runner-action  