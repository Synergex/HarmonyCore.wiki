## General Overview
Traditional bridge is made up of library code that is provided as part of Harmony Core and additionally Codegen templates that are used when at least partially used in both a xfServerPlus migration and a from scratch implementation. At its simplest, a traditional bridge implementation results in a runnable DBR, that listens on standard in/out using the JSON RPC 2.0 protocol. In either case the new project template for Harmony Core already includes all of the necessary stubs and library code.

## Without Codegen


### Codegen structure arguments
{{TODO}}
### Implement a dispatcher
Start by adding a basic dispatcher class with the following contents
```
import TraditionalBridge.Test.Methods
import System.Collections
import Harmony.TraditionalBridge
import Json
import TraditionalBridge.Test.Models

.ifdef DBLV11
import System.Text.Json
.define JSON_ELEMENT @JsonElement
.else
.define JSON_ELEMENT @JsonValue
.endc

namespace TraditionalBridge.Test.Dispatcher

    public class MyDispatcher extends RoutineStub

        protected override method DispatchInternal, void
            required in name,       string
            required in callFrame,  JSON_ELEMENT
            required in serializer, @DispatchSerializer
            required in dispatcher, @RoutineDispatcher
            record
                arguments,			JSON_ELEMENT
            endrecord
        proc
            ;;------------------------------------------------------------
            ;;Process inbound arguments

            arguments = callFrame.GetProperty("params")
        endmethod

    endclass
```


### Register a dispatcher to be callable
In RoutineDispatcher.dbl we need to register our newly created dispatcher. This is done by adding to the mDispatchStubs collection inside the constructor.

```
mDispatchStubs.Add("MyRoutine", new MyDispatcher())
```
### Create a client callable wrapper

## Migrating from xfServerPlus using Codegen
{{TODO}}

## Updating library code and templates
{{TODO}}