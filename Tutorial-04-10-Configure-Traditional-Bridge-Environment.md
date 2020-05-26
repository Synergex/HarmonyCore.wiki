![Harmony Core Logo](images/logo.png)

# Configure Traditional Bridge Environment

All of the individual pieces are now in place, and all that remains is to plug in some custom code into the service startup pipeline to tell Harmony Core about the Traditional Bridge service and controller that are now available.

We'll be providing the necessary custom startup code via a partial implementation of the `Services.Startup` class, and if you look in the `Services` project, you should already have a file named `StartupCustom.dbl` from when you plugged in code related to your [Primary Key Generator](Tutorial-02-14-Primary-Key-Factory-Class#making-the-code-available-as-a-service) class in the previous tutorial. You will simply add a little more code into that class.

## Add Custom Startup Code

1. In the `Services` project, edit the file `StartupCustom.dbl`.

### Determine the Traditional Bridge Directory

2. Scroll to the BOTTOM of the `ConfigureServicesCustom` method, and add this code immediately before the `endmethod` statement.

   ```
   data traditionalBridgeDirectory, string

   if (_env.IsDevelopment()) then
   begin
       traditionalBridgeDirectory = Path.GetFullPath(Path.Combine(Path.GetDirectoryName(^typeof(Startup).Assembly.Location),"..\..\..\..\TraditionalBridge\bin\Debug\x64"))
   end
   else
   begin
       traditionalBridgeDirectory = Path.GetFullPath(Path.GetDirectoryName(^typeof(Startup).Assembly.Location))
   end
   ```

This code ...

3. Now add this code, immediately below the code you just added:

   ```
   data launchCommand, string, Path.Combine(traditionalBridgeDirectory,"launch.bat")
   data environmentVariables, @Dictionary<string,string>,new Dictionary<string,string>(){{"HARMONY_LOG_LEVEL","6"}}
   ```

This code ...

4. Now add this code, immediately below the code you just added:

   ```
   data contextPool, @ExternalContextPool<TraditionalBridgeService>, new ExternalContextPool<TraditionalBridgeService>
   &    (
   &    launchCommand,
   &    "optional_command_parameters",
   &    traditionalBridgeDirectory,
   &    environmentVariables,
   &    4
   &    ) 
   ```

This code ...

5. Finally add this code, immediately below the code you just added:

   ```
   ;;-----------------------------------------------------------------
   ;; Make 'TraditionalBridgeService' available as a DI service

   services.AddSingleton<IContextFactory<TraditionalBridgeService>>(contextPool)
   services.AddContextPool<TraditionalBridgeService>()        
   ```

This code ...

6. Save the file.

## Build the Code

Before moving on, make sure the project builds:

7. Right-click on the `Services.Controllers` project and select `Build`.

8. Check the `Output` window and verify that the build was successful.

   ```
   1>------ Build started: Project: Services.Controllers, Configuration: Any CPU ------
   ========== Build: 1 succeeded, 0 failed, 2 up-to-date, 0 skipped ==========
   ```

## Create Launch.bat




***
> Next topic: [Test Traditional Bridge](Tutorial-04-11-Test-Traditional-Bridge)
***