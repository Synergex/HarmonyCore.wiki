## Create a Deployment Folder
First create a folder where you would like a runtime copy of your application to be placed. This could be the folder where IIS will actually run the application from, or it could be an intermediate staging folder from where you will copy the files to your IIS directory.

## Publish your Applicaiton
Having created a target folder the next step is to actually publish the application to that folder. This is achieved by opening a Windows command prompt and issuing a `dotnet publish` command, like this:
```
dotnet publish -c Debug -r win7-x64 -o %DeployDir%
```
Note that this example command relies on the environment variable `%DeployDir%` to specify the actual location that the deployed files will be copied to.

This command should be executed from the folder that contains the projects self-hosting program. If you used the Harmony Core project templates this will be the `Services.Host` project folder.

The command will generate lots of output, and it is normal to see various warning messages displayed in yellow, but you don't want to see any error messages displayed in red. If you do then you'll need to investigate and figure out what the problem is.

If the publish completes successfully you should find lots of files in the `%DeployDir%` folder.

## Add Traditional Bridge Files

If your project contains any Synergy Traditional Bridge files that are executed IN PROCESS in the Windows environment then you will need to include those files in the deployment. Exactly what you will need to do depends on how you configured your Traditional Bridge environment. In our standard demo environment we create a DBR program that executes the traditional Synergy code, and a batch file that is actually launched by the Harmony Core service when it needs to create an instance of the Traditional Bridge host. In this scenario we copy the DBR and BAT files into the root directory of the deployment folder along with all the files that the `dotnet publish` command provided.

## Create an IIS Application

## Configure Environment Variables

## Configure the IIS Application Pool

## Start and Test the IIS Application

## Example Publish Batch File

Here is an example of a batch file that could be used to automate the process of preparing a new deployment of your application:
```
@echo off
setlocal

set DeployDir=%~dp0HarmonyCoreDemoIIS_PUBLISH\
if not exist %DeployDir%\. mkdir %DeployDir%

set SolutionDir=%~dp0HarmonyCoreDemoIIS\
pushd %SolutionDir%

pushd Services.Host
dotnet publish -c Debug -r win7-x64 -o %DeployDir%
popd

if not exist %DeployDir%\SampleData\. mkdir %DeployDir%\SampleData
copy SampleData\*.* %DeployDir%\SampleData

copy TraditionalBridge\bin\Debug\x64\launch.bat %DeployDir%
copy TraditionalBridge\bin\Debug\x64\TraditionalBridgeHost.dbr %DeployDir%

popd
endlocal
pause
```
As you can see the batch file uses two environment variables, SolutionDir which points to the root folder of the development project and DeployDir which points to the folder where a runtime copy of the application should be created.
