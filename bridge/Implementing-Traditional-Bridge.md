## General Overview
Traditional bridge is made up of library code that is provided as part of Harmony Core and additionally Codegen templates that are used when at least partially used in both a xfServerPlus migration and a from scratch implementation. At its simplest, a traditional bridge implementation results in a runnable DBR, that listens on standard in/out using the JSON RPC 2.0 protocol. In either case the new project template for Harmony Core already includes all of the necessary stubs and library code.

## Without Codegen

### Codegen structure arguments
{{TODO: GUI screenshot for selecting Traditional bridge only structure generation}}
{{TODO: GUI screenshot for selecting OData or TB structure generation}}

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
                arguments,          JSON_ELEMENT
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

### Create a client callable wrapper for primitive data types
Integer, float, double, string and decimal data types are translated into underlying synergy data types on the server side. This means client callable wrappers are very simple.

```
public class ExternalCallContext extends DynamicCallProvider

    public method ExternalCallContext
        connection, @IDynamicCallConnection
        endparams
        parent(connection)
    proc
    endmethod

    public async method PassParameters, @Task<string>
        intParam, int
        stringParam, @string
        decParam, decimal
    proc
        ;;CallMethod takes the method name to call along with the parameters and a dummy value
        ;;used to determine the expected return type if there is a return value
        data resultTpl = await CallMethod("PassParameters", intParam, stringParam, decParam, String.Empty)
        ;;resultTpl contains the result of the remote procedure call
        ;;Item1 is the return value if one exists
        ;;Item2 is an array of the returned parameter values for inout and out parameters
        mreturn (@string)resultTpl.Item1
    endmethod

endclass
```

### Client callable wrappers for collections
Collection support on the server is currently limited to ArrayList, memory handles, dynamic arrays, and pseudo arrays. This support allows for element types of a collection to be primitives, synergy structures or `DataObjects`. 

```
public class ExternalCallContext extends DynamicCallProvider

    public method ExternalCallContext
        connection, @IDynamicCallConnection
        endparams
        parent(connection)
    proc
    endmethod

    public async method GetAllCustomers, @Task<List<Customer>>
    proc
        ;;CallMethod takes the method name to call along with the parameters and a dummy value
        ;;used to determine the expected return type if there is a return value
        data resultTpl = await CallMethod("GetAllCustomers", new List<Customer>())
        ;;resultTpl contains the result of the remote procedure call
        ;;Item1 is the return value if one exists
        ;;Item2 is an array of the returned parameter values for inout and out parameters
        mreturn ((@IEnumerable<Customer>)resultTpl.Item2[1]).ToList()
    endmethod

endclass
```

### Client callable wrappers for structures
In order to support structure arguments in traditional bridge, you will need to have matching `DataObjects` on both the Server (Traditional Synergy) and Client (.Net Code). For the client side we use the same `DataObject` templates used else where in .net code. `ODataMetadata.tpl` and `ODataModel.tpl`. 

{{TODO insert screenshot from GUI tool}}

Once you have your `DataObjects` generated, you can make use of them inside your `DynamicCallProvider` implementation, the same way you would pass a primitive argument type.

```
public class ExternalCallContext extends DynamicCallProvider
    public method ExternalCallContext
        connection, @IDynamicCallConnection
        endparams
        parent(connection)
    proc
    endmethod

    public async method ProcessCustomerStructure, @Task<Customer>
        customer, @Customer
    proc
        ;;CallMethod takes the method name to call along with the parameters and a dummy value
        ;;used to determine the expected return type if there is a return value
        data resultTpl = await CallMethod("ProcessCustomerStructure", customer)
        ;;resultTpl contains the result of the remote procedure call
        ;;Item1 is the return value if one exists
        ;;Item2 is an array of the returned parameter values for inout and out parameters
        mreturn (@Customer)resultTpl.Item2[1]
    endmethod
endclass
```

### Client callable wrappers for optional parameters
When migrating from xfNetLink COM, you might find that you've made use of optional parameters. Traditional bridge offers support for optional parameters at approximately the same level of type support that is offered by xfNetLink COM. That means primitive arguments (a,d,i,n). 

```
public class ExternalCallContext extends DynamicCallProvider

    public method ExternalCallContext
        connection, @IDynamicCallConnection
        endparams
        parent(connection)
    proc
    endmethod

    public async method Arbitrario_Optional, @Task<ArbitrarioOptionalReturnType>
        parm, @ArbitrarioOptionalParameter
    proc
        ;;calls to ArgumentHelper.MaybeOptional translate null's into not passed data types under the hood
        data resultTpl = await CallMethod("arbitrario_optional", parm.p1, ArgumentHelper.MaybeOptional(parm.p2), ArgumentHelper.MaybeOptional(parm.p3), ArgumentHelper.MaybeOptional(parm.p4))
        data resultArray = resultTpl.Item2.ToList()
        data returnValue = new ArbitrarioOptionalReturnType()
        returnValue.p3 = ^as(resultArray[2], @string)
        ;;If a value type is optional, like the int below, you will need to define it as nullable to allow an un-passed value
        returnValue.p4 = ^as(resultArray[3], Nullable<int>)
        mreturn returnValue
    endmethod

    public class ArbitrarioOptionalParameter
        public readwrite property p1, int
        public readwrite property p2, @string
        public readwrite property p3, @string
        public readwrite property p4, int?
    endclass

    public class ArbitrarioOptionalReturnType
        public readwrite property p3, @string
        public readwrite property p4, int?
    endclass

endclass
```

### DynamicCallProvider
`DynamicCallProvider` is used as a helper for you to subclass your callable wrappers from. The way you actually make use of it is by registering it during startup.

```
public partial class Startup

    partial method ConfigureServicesCustom, void
        services, @IServiceCollection 
    proc
        data contextPool,@ExternalContextPool<ExternalCallContext>, new ExternalContextPool<ExternalCallContext>(Environment.GetEnvironmentVariable("SYNERGYDE64") + "dbl\bin\dbs.exe", 'TraditionalBridge.Test.dbr', Path.GetFullPath(Path.Combine(solutionDir ?? (currentDirectory + "..\..\..\..\..\"), "TestDir")), ^null, 4, true) 

        services.AddSingleton<IContextFactory<ExternalCallContext>>(contextPool)
        services.AddContextPool<ExternalCallContext>()
    endmethod

endclass
``` 
the above snippet is intended to go in a non generated source file, but because of its use of partial methods, it ends up getting called by generated code from Startup.dbl. 

## Migrating from xfServerPlus using Codegen
The steps for performing a migration from xfServerPlus are very simple. All you need is an smc xml export along with your repository. This file can be manually maintained or produced by the compiler using xfMethod attributes.

{{TODO: screenshot from GUI}}

Codegen will produce all of the server side traditional synergy code required for calling your methods, along with callable wrappers and optionally WebAPI controllers, OData controllers and a signalR hub. All that needs to be manually configured is to register the produced DynamicCallProvider as demonstrated above.

## Updating library code and templates
{{TODO}}