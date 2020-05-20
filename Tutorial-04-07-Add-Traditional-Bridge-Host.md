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

## Log any unexpected exceptions

***
> Next topic: [Add Helper Service Class](Tutorial-04-08-Add-Helper-Service-Class)
***