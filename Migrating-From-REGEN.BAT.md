![Harmony Core Logo](images/Harmony-Core-Logo-Horizontal-Color_whitebackground.jpg)

# Migrating from regen.bat to the Harmony Core CLI Tool

If you've been using the `regen.bat` file to control code generation for your Harmony Core solution, you can easily move to the Harmony Core CLI Tool. The CLI Tool replaces `regen.bat` and provides a graphical user interface (GUI) for configuring and running code generation. With the CLI Tool, you can

- configure code generation options through an interactive interface.
- control Harmony Core component regeneration without manually editing scripts.
- validate your configuration.
- add or update Traditional Bridge projects.
- synchronize generated code with your Visual Studio solution.

For an overview of the tool and its capabilities, see [Introduction to the Harmony Core CLI Tool](Harmony-Core-CLI-Tool).

---

## Steps to Convert Your Project

### 1. Check for Regen.bat
Ensure your Harmony Core solution includes `regen.bat` (or `regen_config.bat` for older projects) in its solution directory. Note that this file must reside in the solution directory, not in a subfolder.

### 2. Launch the CLI Tool GUI
From a terminal, navigate to the solution directory for your Harmony Core solution and run the following command:
```
harmonycore gui
```

The tool will display a "Loading Solution..." message while initializing.

- If there is no `Harmony.Core.CodeGen.json` file in the solution directory, the CLI Tool will automatically import settings from `regen.bat` on startup and create `Harmony.Core.CodeGen.json` in the solution directory. 
- If there already is a `Harmony.Core.CodeGen.json` file in this directory, the CLI Tool will load that file and will not automatically import `regen.bat`. 

Note: If you want to re-import from `regen.bat` and overwrite your current `Harmony.Core.CodeGen.json` (for example, if you edited `regen.bat` and want to pull those changes back in), use the CLI Tool's **File > Import** menu command. It reloads `regen.bat` from the solution directory.

### 3. Confirm That the Import Was Successful
After the import completes, the solution directory should include a `Harmony.Core.CodeGen.json` file, the CLI Tool GUI screens should now display information for your solution, and the **Structures** tab should show any repository structures that were specified in `regen.bat`.

### 4. Save and Regenerate

You can now choose **Codegen > Regen** to regenerate Harmony Core code, or select **Codegen > Sync VS** to regenerate code and update your Visual Studio solution with generated files.

