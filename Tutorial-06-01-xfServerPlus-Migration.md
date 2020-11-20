![Harmony Core Logo](images/logo.png)

# Migrating from xfServerPlus

Migrating from xfServerPlus to Harmony Core's Traditional Bridge is simple.

In this tutorial, we're going to assume that you already have a full Harmony Core solution up and running. We're also going to assume that you have used the Synergy Method Definition Utility to generate your `smc.xml`. The only remaining thing you need to do is to integrate your old xfServerPlus methods into Traditional Bridge.

## regen.bat Setup

We first need to do some setup in `regen.bat`. Open up your `regen.bat` and enable `ENABLE_XFSERVERPLUS_MIGRATION`. Then, scroll 2/3rds of the way down the file, and set the `SMC_XML_FILE` and `SMC_INTERFACE` to the location of your `smc.xml` file and the name of your SMC interface, respectively.

## Regen with the Harmony Core CLI Tool

Next, we need to do is get a hold of the Harmony Core CLI Tool. If you don't have this on your computer, in a command prompt, type:
```
dotnet tool install -g Harmony.Core.CliTool
```

If you already have the CLI Tool, we recommend that you check for updates to it, like so:
```
dotnet tool update -g Harmony.Core.CliTool
```

Afterwards, open your Harmony Core solution with Visual Studio and use `Tools > Command Prompt (x64)` to open a command prompt window.

Inside the command prompt, type `cd ..` to move up to the solution directory.

Type `harmonycore regen` and wait for your code to regenerate. This step may take up to an hour, depending on the size and complexity of your repository and method catalog, so go ahead and find something else to do in the meantime.

![](https://i.imgur.com/7Z3JCB6.png)

Traditional Bridge files have been generated and you need to add them all to your Harmony Core solution. But first we need to create the Traditional Bridge project. To do that, follow these [two](https://github.com/Synergex/HarmonyCore/wiki/Tutorial-04-02-Add-Traditional-Bridge-Project) [tutorials](https://github.com/Synergex/HarmonyCore/wiki/Tutorial-04-03-Add-Traditional-Bridge-Library-Code) and then come back when you're done.

After the Traditional Bridge project has been created by you, and you have added the initial files, you can now add the generated files in the Traditional Bridge folder to the Traditional Bridge project. To do this, open up an explorer window to the `TraditionalBridge` project, and drag every folder to the the Solution Explorer, under the `TraditionalBridge` project.

Before we move on, let's make sure the Traditional Bridge project builds. Right-clik on the `TraditionalBridge` project and select `Build`. Then check the `Output` window and verifyt hat the build was successful.

   ```
   1>------ Build started: Project: TraditionalBridge, Configuration: Debug x64 ------
   ========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
   ```

***
> Next topic: [Add Traditional Bridge Routines](utorial-04-10-Configure-Traditional-Bridge-Environment)
***
