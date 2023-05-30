![Harmony Core Logo](images/logo.png)

# Tutorial 4: Add Traditional Bridge Library Code
At this point we're going to use the [Harmony Core Upgrade Tool](Updating-Harmony-Core) to make sure the Traditional Bridge project, including templates and Traditional Bridge library code, is up to date. The Harmony Core upgrade tool will do three things:

* Check all of your projects and make sure you are using the latest released version of Harmony Core and appropriate versions of all dependencies.

* Provide updated versions of all CodeGen templates.

* Add Traditional Bridge library code into your new `Bridge` folder.

1. In Visual Studio select `Tools > Command Prompt (x64)` to open a command prompt window.

5. Then select `File > Close Solution` from the Visual Studio menu to close the Harmony Core solution.

6. In the command prompt window, move up one level to your main solution directory and execute the following command:

   ```
   cd ..
   harmonycore upgrade-latest
   ```

   You will be required to enter `YES` to confirm the upgrade, and you should see output similar to this:

   ```
   Scanning 'C:\hc\tutorial\MyApi' for HarmonyCore project files
   Using MSBuild from path: C:\Program Files\dotnet\sdk\6.0.402

   This utility will make significant changes to projects and other source files in your Harmony Core development environment. Before running this tool we recommend checking the current state of your development environment into your source code repository or making a backup copy of the environment if you don't use source code control.  

   Type YES to proceed:
   YES
   Updating template files in C:\hc\tutorial\MyApi\Templates
   Found template files in C:\hc\tutorial\MyApi\Templates\MySQL
   Found template files in C:\hc\tutorial\MyApi\Templates\SignalR
   Found template files in C:\hc\tutorial\MyApi\Templates\ReactRedux
   Found template files in C:\hc\tutorial\MyApi\Templates\TypeScript
   Found template files in C:\hc\tutorial\MyApi\Templates\TraditionalBridge
   Updating traditional bridge files in C:\hc\tutorial\MyApi\TraditionalBridge\Bridge
   ```

If your solution was using an earlier version of Harmony Core, it will have been updated to the latest version, and the upgrade tool should have provided the latest version of the Traditional Bridge library code into your new `Bridge` folder.

7. Close the command prompt, and then return to Visual Studio and open the solution.

***
> Next topic: [Add Traditional Bridge Routines](Tutorial-04-04-Add-Traditional-Bridge-Routines)
***