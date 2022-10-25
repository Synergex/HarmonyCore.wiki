![Harmony Core Logo](images/logo.png)

# Add a Traditional Bridge Project

This tutorial assumes that you have already followed the [Building a Service From Scratch](Tutorial-02-01-Building-a-Service-From-Scratch) tutorial and that you have an existing and working Harmony Core service that does not include a [Traditional Bridge](Traditional-Bridge) environment.

Adding Traditional Bridge to an existing solution typically involves adding a new traditional Synergy project to the solution, as well as adding code into several of the existing .NET projects in the solution, specifically the `Services` and `Services.Controllers` projects, and maybe also the `Services.Models` project.

On the traditional Synergy side, a Traditional Bridge environment is usually implemented within a simple console application (DBR) that we refer to as the `Traditional Bridge host program`. But you might also choose to organize and deploy some of the code via additional ELB projects. It really depends on how complex your environment is.

The Traditional Bridge host program will:

* Listen for request messages from Harmony Core, sent via `standard in` (TT:).
* Decode requests to determine which routine is to be called and to determine values for any inbound parameters.
* Execute subroutines and functions as directed, passing all appropriate parameters.
* Construct an appropriate response message based on the return values and/or the value of any out parameters.
* Send the response back to Harmony Core via `standard out` (TT:).

The format of the request and response messages is defined by a standard protocol called [JSON RPC 2.0](https://www.jsonrpc.org/specification). This mechanism is described in more detail in the [Dynamic Call Protocol](Dynamic-Call-Protocol) topic.

In this tutorial, the Traditional Bridge environment will be implemented on Windows, in the same solution as the Harmony Core services, but remember that in some cases this will not be the case. The Traditional Bridge code could be built and run on Windows, UNIX, Linux, or OpenVMS.

## Open Your Solution

1. Start Visual Studio and open the Harmony Core solution that you want to add a Traditional Bridge environment to.

## Add a TraditionalBridge Project

2. In `Solution Explorer`, right-click on the main solution then select `Add > New Project...`.

3. At the top of the `Add New Project` dialog, enter `Synergy DBR` in the search box, then locate and select the project template named `Traditional Application (DBR)`.

4. Click the `Next` button.

5. In the `Project name` field, enter `TraditionalBridge`.

6. Press the `Create` button to create the new project and add it to the solution.

You will notice that a sample program named `Program.dbl` has been included in the new project. There is no rule for what a Traditional Bridge host program should be named, but we suggest `TraditionalBridgeHost`.

7. In `Solution Explorer`, in the new `TraditionalBridge` project, right-click on the `Program.dbl`, select `Rename`, and change the name of the file to `TraditionalBridgeHost.dbl`.

8. Although not absolutely required, open the source file and add the name `TraditionalBridgeHost` to the `main` compiler directive also.

You also need to make sure that the Visual Studio build system produces a DBR with the same name, because by default the name of the project file will be used.

9. In `Solution Explorer`, right-click on the `TraditionalBridge` project, and select `Properties`. Then go to the `Application` tab, change the value of the `Output name` field to `TraditionalBridgeHost`, then save and close the project properties dialog.

Unless you have changed it, the .NET code in your solution may be defaulting to being built for `Any CPU`, and the new TraditionalBridge project that you just added is probably defaulting to being built for x86 (32-bit). Though it's not an absolute requirement, we'll make sure the environment builds the code for x64 (64-bit).

10. In `Solution Explorer`, right-click on the main solution and select `Configuration Manager...`.

    ![Configuration Manager](images/ConfigurationManager.png)

11. Make sure the TraditionalBridge `Platform` is set to `x64` and the checkbox in the `Build` column is selected.

12. Change the `Active solution configuration` to `Release`, then once again make sure the TraditionalBridge `Platform` is set to `x64`.

13. Click the `Close` button to save your changes and close the dialog.

## Build the Code

Before we move on, let's make sure the project builds:

14. Right-click on the `TraditionalBridge` project and select `Build`.

15. Check the `Output` window and verify that the build was successful.

    ```
    1>------ Build started: Project: TraditionalBridge, Configuration: Debug x64 ------
    ========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
    ```

***
> Next topic: [Add Traditional Bridge Library Code](Tutorial-04-03-Add-Traditional-Bridge-Library-Code)
***