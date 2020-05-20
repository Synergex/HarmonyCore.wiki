![Harmony Core Logo](images/logo.png)

# Tutorial 4: Add Dispatcher Classes

For each traditional Synergy routine, you must add a dispatcher, which is a class that inherits from the `RoutineStub` class which is defined in the Traditional Bridge library code, and which has helper methods for serializing and deserializing, exception handling, and logging (see [RoutineDispatcher.dbl](https://github.com/Synergex/HarmonyCore/blob/da120b82f639c13c984281ba9927ac33c86a6111/TraditionalBridge/RoutineDispatcher.dbl) for more information).

Each method dispatcher class does these things:

* De-serializes any `in` or `inout` parameters from a JSON-RPC request message into suitable variables, and prepares variables for any `out` parameters and function `return values`.
* Calls the underlying subroutine or function, passing the parameter variables.
* Serializes any `inout` parameters, `out` parameters or function `return values` into a JSON-RPC response message.




Put each dispatcher class in a separate file in the Dispatchers folder in the TraditionalBridge project.

A dispatcher file must have the following, as illustrated in the example dispatcher code that follows this list:

* The imports and compiler directives shown in the example dispatcher below.
* A namespace that is used consistently for all dispatchers. For example, you could use `TraditionalBridge.Dispatchers` as shown in the example below.
* A dispatcher class—i.e., a public class that extends `RoutineStub`.
* A dispatcher class method with the signature shown in the example below and the following record/fields and calls: 
    * A record with a field for each parameter for the traditional Synergy routine and a JSON_ELEMENT field for inbound arguments. (JSON_ELEMENT is defined as either a `System.Text.JsonElement` or `System.Json.JsonValue`; see compiler directives in the example below.) The record in the example below has four fields: three for the parameters for the `AddTwoNumbers` routine and one JSON_ELEMENT field.
    * A `callFrame.GetProperty(“params”)` call to get inbound arguments from JSON-RPC 2.0 calls and assign them to the JSON_ELEMENT field in the record you defined for this method.
    * A call to the traditional Synergy routine using the fields you created for inbound arguments.
    * A `serializer.ArgumentData()` call for returned arguments. This method is in [Serializer.v11.dbl](https://github.com/Synergex/HarmonyCore/blob/07a822b63ca0b00f2736e2b493dc015115dbd5bf/TraditionalBridge/Serializer.V11.dbl) (for Synergy/DE 11) or [Serializer.dbl](https://github.com/Synergex/HarmonyCore/blob/07a822b63ca0b00f2736e2b493dc015115dbd5bf/TraditionalBridge/Serializer.dbl) for Synergy/DE 10.

When you first create a solution from the harmonycore template, the sample TraditionalBridge project has three sample dispatchers (one for each of the sample traditional Synergy routines): AddTwoNumbers.dbl, GetEnvironment.dbl, and GetLogicalName.dbl. The following is for the `AddTwoNumbers` method:

```
;;*****************************************************************************
;;
;; Title:       AddTwoNumbersDispatcher.dbl
;;
;; Description: Dispatcher class for calls to AddTwoNumbers
;;
;;*****************************************************************************

import Harmony.TraditionalBridge
import Json
import System
import System.Collections

.ifdef DBLV11
import System.Text.Json
.define JSON_ELEMENT @JsonElement
.else
.define JSON_ELEMENT @JsonValue
.endc

namespace TraditionalBridge.Dispatchers

    ;;; <summary>
    ;;; Dispatcher for AddTwoNumbers
    ;;; </summary>
    public class AddTwoNumbersDispatcher extends RoutineStub

        ;;; <summary>
        ;;; Dispatch to AddTwoNumbers
        ;;; </summary>
        ;;; <param name="name"></param>
        ;;; <param name="callFrame"></param>
        ;;; <param name="serializer">Outbound data serializer</param>
        ;;; <param name="dispatcher"></param>
        protected override method DispatchInternal, void
            required in name,       string
            required in callFrame,  JSON_ELEMENT
            required in serializer, @DispatchSerializer
            required in dispatcher, @RoutineDispatcher

            ;;Declare data for any parameters and/or return value
            record
                arguments,          JSON_ELEMENT
                arg1,               decimal
                arg2,               decimal
                arg3,               decimal
            endrecord
        proc
            ;;------------------------------------------------------------
            ;;Process inbound arguments

            arguments = callFrame.GetProperty("params")

            ;;Arguiments 1 and 2 are passed
            arg1 = dispatcher.GetImplied(arguments[1])
            arg2 = dispatcher.GetImplied(arguments[2])

            ;;------------------------------------------------------------
            ;; Call the underlying routine

            xcall AddTwoNumbers(arg1,arg2,arg3)

            ;;------------------------------------------------------------
            ;;Process outbound return value and parameters

            ;;Argument 3 is the returned
            serializer.ArgumentData(3,arg3,FieldDataType.ImpliedDecimal,28,10,false)

        endmethod

    endclass

endnamespace
```





***
> Next topic: [Add Main Dispatcher Class](Tutorial-04-06-Add-Main-Dispatcher-Class)
***