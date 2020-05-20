![Harmony Core Logo](images/logo.png)

# Tutorial 4: Add Traditional Bridge Library Code

Having added a Traditional Bridge project to your Harmony Core solution, the next step is to add the Traditional Bridge library code to the new project. This library code is a collection of pre-written helper code that is provided by Harmony Core to help you deal with JSON data, receive, parse, construct and send JSON-RPC messages, and more.

As you work through this tutorial you will be adding various types of code into the TraditionalBridge project, so it's a good idea to use folders to segregate the different types of code.

1. In `Solution Explorer`, right-click on the `TraditionalBridge` project, select `New Folder`, and name the folder `Bridge`.

We're going to use the [Harmony Core Upgrade Tool](Updating-Harmony-Core) to provide the Traditional Bridge library code into our new project, but we need to give it a hint where we want it to put the code by creating a source file that it is coded to look for.

2. Right-click on the new `Bridge` folder, select `Add > Class...`, name the class `RoutineDispatcher.dbl`, and click the `Add` button to add the new file.

Now you can use the project upgrade tool, which will do three things:

* Check all of your projects and make sure that you are using the latest released version of Harmony Core, and appropriate versions of all dependencies.
* Provide updated versions of all CodeGen templates.
* Add the Traditional Bridge library code into your new `Bridge` folder.

3. Use `Tools > Command Prompt (x64)` to open a command prompt window.

4. Move up one level to your main solution directory.

   ```
   cd ..
   ```

5. Execute the following command to run the update tool:

   ```
   harmonycore upgrade-latest
   ```

   You will be required to enter `YES` to confirm the upgrade, and you should see output similar to this:

   ```
   Scanning 'D:\HC_WEBINAR_MyDemoApi' for HarmonyCore project files
   This utility will make significant changes to projects and other source files in your Harmony Core development 
   environment. Before running this tool we recommend checking the current state of your development environment into your 
   source code repository, taking a backup copy of the environment if you don't use source code control.

   Type YES to proceed:
   YES
   Updating template files in D:\HC_WEBINAR_MyDemoApi\Templates
   Found template files in D:\HC_WEBINAR_MyDemoApi\Templates\SignalR
   Found template files in D:\HC_WEBINAR_MyDemoApi\Templates\TraditionalBridge
   Updating traditional bridge files in D:\HC_WEBINAR_MyDemoApi\TraditionalBridge\Bridge
   ```


***
> Next topic: [Add Traditional Bridge Routines](Tutorial-04-04-Add-Traditional-Bridge-Routines)
***