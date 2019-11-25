![Harmony Core Logo](images/logo.png)

## Prerequisites
The following prerequisites must be installed on the target system in order to run even when publishing a self contained application.

* [C++ Runtime libraries](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads)
* [ASP.Net Core Hosting Module](https://www.microsoft.com/net/permalink/dotnetcore-current-windows-runtime-bundle-installer)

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
If your project includes services that are backed by a Traditional Bridge environment then you will need to ensure that the files required to operate that environment are deployed when you deploy your Harmony Core service. What you will need to do will depend on how your Traditional Bridge environment operates.

### Local Traditional Bridge
If your project contains any Synergy Traditional Bridge files that are executed IN PROCESS in the Windows environment then you will need to include those files in the deployment. Exactly what you will need to do depends on how you configured your Traditional Bridge environment. In our standard demo environment we create a DBR program that executes the traditional Synergy code, and a batch file that is actually launched by the Harmony Core service when it needs to create an instance of the Traditional Bridge host. In this scenario we copy the DBR and BAT files into the root directory of the deployment folder along with all the files that the `dotnet publish` command provided.

### Remote Traditional Bridge
If your service uses Traditional Bridge but via the SSH mechanism to connect to and run code on on a different server then you will obviously need to implement a process to deploy updated code to and configure that environment as necessary.

## Configure Environment Variables
If your application relies on runtime environment variables and does not set those variables in your own code then you will need to cause those environment variables to be set by some other means. One way do do this is via the Harmony Core AppSettings.json file. You can find information about setting environment variables this way on the [Synergy Logicals](Synergy-Logicals) page.

## Create an IIS Application
Having successfully deployed your application for the first time the next step is to create and configure an IIS web site to host the application. The basic steps are as follows:

1. Open the Internet Information Server Manager Application.
2. Right-click on the **Sites** folder and select **Add Website...**.
3. Provide a name for the site in the **Site name** field. Note that a new **Application pool** will also be created with the same name.
4. Enter or browse to the folder containing the deployed copy of your application in the **Physical path** field.
5. In the **Binding** box, set the **Type** to *https* and in the **Port** field enter the port number that you want IIS to listen for HTTPS traffic on. This would normally be port 443, unless that port is already used for another HTTPS service.
6. In the **SSL Certificate** list select the certificate to be used. If you are configuring a service under IIS for testing on your development system then you should be able to select and use the **IIS Express Development Certificate**. Otherwise you will need to obtain, install and select the SSL certificate for the service.
7. Change the **Start website immediately** checkbox to be **NOT** checked.
8. Press the OK button to create the new site.
9. Look under **Application Pools" and locate the new application pool that was just created for your service.
10. Double click on the Application Pool to open its configuration dialog.
11. Change the value of **.NET CLR version** to **No Managed Code** then click the **OK** button.
12. Back under the Sites folder, right-click on your new web site and select **Manage Website > Start**.
13. Open a web browser and attempt to navigate to the new IIS site. If your application has a default HTML home page and you are using IIS on your local machine and with the default HTTPS port then you would navigate to:
```
https://localhost
```
If you're not using the default HTTPS port then you could try something like this:
```
https://localhost:456
```
And if your application does not have a default HTML home page, try one of these:
```
https://localhost/odata
https://localhost/odata/v1
```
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
