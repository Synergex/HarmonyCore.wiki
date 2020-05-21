![Harmony Core Logo](images/logo.png)

# Tutorial 4: Add Main Dispatcher Class

Having created dispatcher classes for all of your individual traditional Synergy routines, you must create a master dispatcher class that is responsible for registering your routine dispatcher classes with the Traditional Bridge library code, enabling them to be dispatched to as needed. 

This is what the generic code for the master dispatcher class looks like:

```
;;*****************************************************************************
;;
;; Title:       MethodDispatcher.dbl
;;
;; Description: Declares dispacher classes for exposed methods
;;
;;*****************************************************************************

import Harmony.TraditionalBridge

namespace TraditionalBridge.Dispatchers

    public partial class MethodDispatcher extends RoutineDispatcher

        public method MethodDispatcher
        proc
            ;;Register routine dispatcher classes 
       
        endmethod

    endclass

endnamespace
```

We recommend placing the master dispatcher class in the same folder and namespace as your routine dispatcher classes.

1. Right-click on the Dispatchers folder, select `Add > Class`, and name the new file `MethodDispatcher.dbl`.

2. Replace the current code in the file with the sample scaffolding code shown above.

All that remains is to add a line of code to register all of your individual routine dispatcher classes with the environment.

3. Add the following code to the body of the `MethodDispatcher` constructor method:

   ```
   mDispatchStubs.Add("AddTwoNumbers",  new AddTwoNumbersDispatcher())
   mDispatchStubs.Add("GetEnvironment", new GetEnvironmentDispatcher())
   mDispatchStubs.Add("GetLogicalName", new GetLogicalNameDispatcher())
   ```
4. Save the file

Your master dispatcher class should now look like this:

```
;;*****************************************************************************
;;
;; Title:       MethodDispatcher.dbl
;;
;; Description: Declares dispacher classes for exposed methods
;;
;;*****************************************************************************

import Harmony.TraditionalBridge

namespace TraditionalBridge.Dispatchers

    public partial class MethodDispatcher extends RoutineDispatcher

        public method MethodDispatcher
        proc
            ;;Harmony Core example methods
            mDispatchStubs.Add("AddTwoNumbers",  new AddTwoNumbersDispatcher())
            mDispatchStubs.Add("GetEnvironment", new GetEnvironmentDispatcher())
            mDispatchStubs.Add("GetLogicalName", new GetLogicalNameDispatcher())
       
        endmethod

    endclass

endnamespace

```

## Build the Code

Before we move on, let's make sure the project builds:

5. Right-click on the `TraditionalBridge` project and select `Build`.

6. Check the `Output` window and verify that the build was successful.

   ```
   1>------ Build started: Project: TraditionalBridge, Configuration: Debug x64 ------
   ========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
   ```

***
> Next topic: [Add Traditional Bridge Host](Tutorial-04-07-Add-Traditional-Bridge-Host)
***