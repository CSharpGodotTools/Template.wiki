### Q: I'm encountering errors when I first load the project. What should I do?
A: If you're seeing errors on your first project load, it could be because you're offline or didn't clone the submodules. An internet connection is required when running the project for the first time, after that it's not required. To get submodules, use:

```sh
git submodule update --init --recursive
```

If your .NET SDK version is lower than `8.0.400`, the source generators may not work correctly. Verify your current version by running `dotnet --version` in your terminal. You can download the latest .NET SDK from the following link: [Update .NET SDK](https://dotnet.microsoft.com/download)

### Q: My issue isn't listed here. What should I do?
A: Feel free to search for your issue in the repository's [issues section](https://github.com/CSharpRedotTools/Template/issues). If it hasn't been reported yet, please open a new issue, and I'll be happy to help you.

> [!TIP]
> If you use [GitHub Desktop App](https://github.com/apps/desktop), you can simply discard all changes made by the setup script instead of completely starting over and downloading the repository again if you run into issues. Also fun fact GitHub Desktop App downloads git submodules for you automatically.