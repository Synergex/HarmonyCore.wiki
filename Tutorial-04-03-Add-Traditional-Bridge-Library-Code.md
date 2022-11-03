![Harmony Core Logo](images/logo.png)

# Tutorial 4: Add Traditional Bridge Library Code

Having added a Traditional Bridge project to your Harmony Core solution, the next step is to add the Traditional Bridge library code to the new project. This library code is a collection of pre-written helper code that is provided by Harmony Core to help you with JSON data, to help you receive, parse, construct, and send JSON-RPC messages, and more.

As you work through this tutorial, you will be adding various types of code into the TraditionalBridge project, so it's a good idea to use folders to segregate the different types of code.

1. In `Solution Explorer`, right-click the `TraditionalBridge` project, select `Add > New Folder`, and name the folder `Bridge`.

We're going to use the [Harmony Core Upgrade Tool](Updating-Harmony-Core) to supply the Traditional Bridge library code into our new project. But we need to give it a hint as to where we want it to put the code. We'll do this by creating a source file that it is coded to look for.

2. Right-click on the new `Bridge` folder, select `Add > Class`, name the class `RoutineDispatcher.dbl`, and click the `Add` button to add the new file.

3. In Visual Studio, select `File > Save All` or press `Ctrl+Shift+S`.

Now you can use the project upgrade tool, which will do three things:

* Check all of your projects and make sure you are are using the latest released version of Harmony Core and appropriate versions of all dependencies.

* Provide updated versions of all CodeGen templates.

* Add Traditional Bridge library code into your new `Bridge` folder.

4. Use `Tools > Command Prompt (x64)` to open a command prompt window.

5. In Visual Studio, use `File > Close Solution` to close the Visual Studio solution.

6. Back in the command prompt window, move up one level to your main solution directory and execute the following command:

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

7. Close the command prompt, and then return to Visual Studio and re-open the solution.

8. In `Solution Explorer`, right-click on the `Bridge` folder and select `Add > Existing Item`.

9. Drill into the `Bridge` folder and select all of the DBL files. Then click `Add` to add the files to the project.

   ![Harmony Core Logo](images/BridgeLibraryCode.png)

## Build the Code

Before we move on, let's make sure the project builds:

10. Right-click on the `TraditionalBridge` project and select `Build`.

11. Check the `Output` window and verify that the build was successful.

   ```
   1>------ Build started: Project: TraditionalBridge, Configuration: Debug x64 ------
   ========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
   ```

***
> Next topic: [Add Traditional Bridge Routines](Tutorial-04-04-Add-Traditional-Bridge-Routines)
***