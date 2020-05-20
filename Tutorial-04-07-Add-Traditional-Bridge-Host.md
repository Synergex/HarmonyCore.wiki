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

## Establish Exception Handling

## Open and Configure the Terminal Channel

## Configure and Initialize Logging

## Configure and Start the Dispatcher

## Log any unexpected exceptions

***
> Next topic: [Add Helper Service Class](Tutorial-04-08-Add-Helper-Service-Class)
***