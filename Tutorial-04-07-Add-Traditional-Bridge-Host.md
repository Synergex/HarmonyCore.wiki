![Harmony Core Logo](images/logo.png)

# Tutorial 4: Add Traditional Bridge Host

The traditional Synergy side of your Traditional Bridge environment is almost complete. All that remains is to write the code for the Traditional Bridge host program.

The host program typically performs these steps:

* Opens and configures the terminal channel environment.
* Configures and initializes logging.
* Creates an instance of the master dispatcher class.
* Sends a "READY" message on STDOUT to tell Harmony Core that the host program is running.
* Instructs the master dispatcher class to start listening for and dispatching messages.
* Closes the log file when the master dispatcher exits.
* Gracefully deals with any unexpected exceptions.

## Import Namespaces

The code that you will include in the program will manipulate classes from several namespaces, so we'll start by importing those namespaces to make the classes easier to access:

1. Open `TraditionalBridgeHost.dbl` and add the following code right at the top of the file, before the `main` compiler directive:

   ```
   ;;*****************************************************************************
   ;;
   ;; Title:       TraditionalBridgeHost.dbl
   ;;
   ;; Description: A program to host a Harmony Core Traditional Bridge environment
   ;;              that exposes traditional Synergy business logic to a Harmony
   ;;              Core web service.
   ;;
   ;;*****************************************************************************

   import Harmony.TraditionalBridge
   import Json
   import TraditionalBridge
   import TraditionalBridge.Dispatchers
   ```

## Declare variables

The code that you will be adding to the program will use several variables, so let's add them all now:

2. In the data division, add the following record:

   ```
   record
       ttChan,         i4                  ;;Terminal channel number
       length,         int                 ;;Length of a string
       tmpa,           a10                 ;;Temporary alpha variable
       logLevel,       int                 ;;Logging level.
       logFileName,    string              ;;Log file name
       dispatcher,     @MethodDispatcher   ;;Message dispatcher instance
   endrecord
   ```

## Establish Exception Handling

If any code in this environment fails, we want to trap and log the exception, and exit gracefully. So we'll wrap everything in one big TRY/CATCH statement:

3. Add the following code to the procedure division:

   ```
   try
   begin

   end
   catch(ex, @Exception)
   begin

   end
   endtry
   ```

## Open and Configure the Terminal Channel

Harmony Core will send us JSON-RPC request messages on STDIN, and expects us to respond by sending JSON-RPC response messages on STDOUT. In traditional Synergy, these are both represented by a `terminal channel`. We need to open the terminal, and configure the environment:

4. Add the following code in the TRY block of the TRY/CATCH statement:

   ```
   ;;Configure the environment and open the terminal chanel.
   ;; - STDIN  is the mechanism by which Harmony Core sends us requests
   ;; - STDOUT is the mechanism by which we will issue responses
   xcall flags(1907050020)
   open(ttChan=0,o,"TT:")
   ```

## Configure and Initialize Logging

Although it is possible to debug both sides of a Traditional Bridge environment using Visual Studio, logging is always a valuable debugging tool, particularly in client/server environments. Traditional Bridge incorporates a comprehensive logging subsystem that is configurable to operate at six levels. Normal logging is considered to be level 2, and full verbose logging is achieved at level 6.

5. Add the following code, in the TRY body, below the code you just added:

   ```
   ;;Does the environment define the logging level?
   getlog("HARMONY_LOG_LEVEL", tmpa, length)
   if (length) then
   begin
       logLevel = %integer(tmpa)
   end
   else
   begin
       ;Levels are 1 to 6, 2 is normal logging, 6 is highest logging
       logLevel = 2
   end
        
   ;;Define the log file name
   logFileName = "BRIDGE_" + %string(%jbno) + ".LOG"

   ;;Initiate logging
   Logger.Instance = new Logger(logFileName, logLevel, false)
   ```

## Configure and Start the Dispatcher

You're almost there, it's time to create an instance of the master dispatcher class and let it loose to do its work.

6. Add the following code, in the TRY body, below the logging code you just added:

   ```
   ;;Create a new instance of the main "dispatcher" class
   dispatcher = new MethodDispatcher()
        
   ;;Issue the "READY" message.
   ;;Harmony Core looks for this and considers the connection active when it sees it
   puts(ttChan, "READY" + %char(13)+ %char(10))

   ;;Start dispatching requests
   dispatcher.Dispatch(ttChan)
   ```

   As you can see, this is where the action happens. We create an instance of the `MethodDispatcher` class, we tell Harmony Core that we're ready to go, and we hand control over to the `Dispatch` method.

   From this point, we're out of the picture. The Traditional Bridge library code will take care of receiving requests, dispatching to routines, and issuing responses.

## Log any unexpected exceptions

If anything goes wrong we should deal with it gracefully. That's what the CATCH block of the TRY/CATCH statement is for:

7. Add the following code to the `CATCH` block:

   ```
   ;;If anything failed, log an error if we can
   if (Logger.Instance != ^null)
   begin
       Logger.Instance.Log("DISPATCHER EXITED with exception" + ex.ToString())
   end
   ```

## Close the Log File and STOP

There are two scenarios that can cause the program to terminate:

* The master dispatcher decides to exit from the `Dispatch()` method.
* An exception is trapped and logged.

In both cases, we should close the log file and terminate the application.

8. Add this code after the `TRY/CATCH` block, before the `endmain` compiler directive:

   ```
   ;;Close the log
   if (Logger.Instance != ^null)
   begin
       Logger.Instance.CloseLog()
   end

   stop
   ```

## Build the Code

Before we move on, let's make sure the project builds:

9. Right-click on the `TraditionalBridge` project and select `Build`.

10. Check the `Output` window and verify that the build was successful.

    ```
    1>------ Build started: Project: TraditionalBridge, Configuration: Debug x64 ------
    ========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
    ```

## Run the Code

Let's also make sure the project runs. We can't actually make any requests right now, but we can make sure the host program starts, initializes, and reports that it is ready:

11. Right-click on the `TraditionalBridge` project and select `Debug > Start New Instance`.

You should see a DBR process start, and display the `READY` message:

![Traditional Bridge Host Ready](images/TraditionalBridgeHostReady.png)

If you see the `READY` message then you are done with your traditional Synergy development, and it is now time to start plugging the new functionality into the Harmony Core service on the .NET side.

12. Close the host program.

## Create Launch.bat

If your Traditional Bridge host application will run on Windows, regardless of whether in a local or remote process, you will need to provide an appropriate environment for the program to be able to run. The Synergy environment on Windows is generally configured by calling `"%SYNERGYDE32%dbl\dblvars32.bat"` (for a 32-bit environment) or `"%SYNERGYDE64%dbl\dblvars64.bat"` for 64-bit. But you may also need to configure additional environment variables, or other things, based on the requirements of your code.

For this reason we generally recommend having Harmony Core launch a batch file on Windows, and use that batch file to configure whatever runtime environment is necessary. This is generally not needed on other systems such as UNIX, Linux or OpenVMS, because in those cases you can generally use command shell login scripts to perform any necessary configuration.

13. In `Solution Explorer`, right-click on the `TraditionalBridge` project and select `Add > New Item...`.

14. Select the `Text File` item template and change the name of the new file to `launch.bat` before clicking the `Add` button.

15. Copy and paste the following code into the new batch file:

    ```
    @echo off
    pushd %~dp0
    setlocal

    rem Set any environment required by the underlying methods

    rem Configure a Synergy environment
    rem call "%SYNERGYDE32%dbl\dblvars32.bat"
    call "%SYNERGYDE64%dbl\dblvars64.bat"

    rem Launch the host program
    dbs TraditionalBridgeHost.dbr

    rem Launch the host program for remote debugging
    rem dbr -dv -rd 4444:60 TraditionalBridgeHost.dbr

    endlocal
    popd
    ```

16. Save the file.

Notice that the script in the file defaults to calling `dblvars64.bat`, which should be in line with the way that you configured your build environment earlier.

Also notice that by default the file launches the TraditionalBridgeHost.dbr using the `dbs` runtime, but there is an alternate command that uses the `dbr` runtime, and also includes the `-dv -rd 4444:60` command-line options. This command can be used as an alternative if you want to start the host program in remote debugging mode and then attach to it using the Visual Studio debugger.

## Deploy Launch.bat

You need to make one final change. The Harmony Core environment that you create will expect to find the `launch.bat` file alongside the TraditionalBridgeHost.dbr file. To make this happen you need to change the value of a property of the batch file in Visual Studio.

17. In `Solution Explorer`, right-click on the new `launch.bat` file and select `Properties`.

18. In the `Properties` dialog, change the value of the `Copy to Output Directory` property to `Copy always`.

This change ensures that the batch file is copied to the appropriate `Bin` folder when running in the Visual Studio development environment, and also that the file becomes part of the distribution when you `publish` your completed application.

You will see how this batch file comes into play later when you configure the Harmony Core environment.

***
> Next topic: [Add Helper Service Class](Tutorial-04-08-Add-Helper-Service-Class)
***