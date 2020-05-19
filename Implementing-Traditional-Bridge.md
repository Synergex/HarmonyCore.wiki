![Harmony Core Logo](images/logo.png)

# Tutorial 4: Implementing Traditional Bridge 


***
**IMPORTANT: THIS TUTORIAL IS AN INCOMPLETE WORK-IN-PROGRESS.**
**PLEASE DO NOT ATTEMPT TO FOLLOW THIS TUTORIAL UNTIL THIS BANNER IS REMOVED!**
***

Traditional Bridge enables you to expose traditional Synergy routines (external functions and subroutines) via endpoints that are part of a Harmony Core web service.

If you create a fully-configured demo project by using the [harmonydemo](Solution-Templates#the-harmonydemo-template), that solution will contain a fully configured and working `TraditionalBridge` project, as well as various other components in other areas of the service (for example additional controller classes, service classes, as well as custom code in the Startup classes to configure the Traditional Bridge environment). In this case you won't be able to follow this tutorial, although you could still read through it as a way of understanding the code that you already have in your solution.

However, if you created your Harmony Core development environment by using the basic [harmonycore](Solution-Templates#the-harmonycore-template), then your solution will not contain any pre-configured environment or code relating to Traditional Bridge, and this tutorial will walk you through the process of adding a Traditional Bridge implementation into your solution.

## Traditional Bridge Components

Traditional Bridge is comprised of several component parts:

* Traditional Synergy library code
  * This code is primarily concerned with dealing with the sending and receiving of messages via the [Dynamic Call Protocol](Dynamic-Call-Protocol), dealing with the serialization and deserialization of JSON data, and providing you with useful helper methods to allow you to receive and return parameters and return values on the traditional Synergy side.
  * You must initially obtain this code from GitHub when you first introduce Traditional Bridge into your environment, then the Harmony Core [Project Upgrade Tool](Updating-Harmony-Core) will help you to keep it up to date.

* .NET Core Library code
  * This code is also primarily concerned with dealing with the sending and receiving of messages via the [Dynamic Call Protocol](Dynamic-Call-Protocol), dealing with the serialization and deserialization of JSON data, and providing you with useful helper methods to allow you to receive and return parameters and return values on the .NET Core side.
  * This code is built into the binary Harmony Core code that you receive from NuGet.

* CodeGen templates
  * Various templates that can be used to generate various kinds of useful content, both on the traditional Synergy and Synergy .NET sides.
  * Most of these templates are related to xfServerPlus migration, but some may be useful when manually creating solutions, particularly if complex types (records) are being passed around between environments.
  * You must initially obtain these templates from GitHub when you first introduce Traditional Bridge into your environment, then the Harmony Core [Project Upgrade Tool](Updating-Harmony-Core) will help you to keep it up to date.

## Implementing Traditional Bridge

There are two ways to implement Traditional Bridge, and depending on your requirements, you may need to use one, or the other, or both. These two ways are:

* Manual implementation
  * Building a Traditional Bridge environment based on hand-written code.

* [xfServerPlus Migration](xfServerPlus-Migration)
  * Using CodeGen to generate a Traditional Bridge environment based on xfServerPlus methods defined in a `Synergy Method Catalog`.

This tutorial uses the manual implementation method, but the [xfServerPlus Migration](xfServerPlus-Migration) method will be covered by an alternate tutorial.

The basic steps will be:

* Add a Traditional Bridge project to the solution
* Download and add the Traditional Bridge library code to the project
* [Add or Reference Traditional Synergy Routines](#Add-or-reference-traditional-synergy-routines)
* [Implement Dispatchers](#Implement-dispatchers)
* [Register Dispatchers](#Register-dispatchers)
* Configure the Traditional Bridge hosting application


* [Add OData Resources (Controllers)](#Add-odata-resources-controllers) 
* [Create Client-Callable Wrappers](#Create-client-callable-wrappers)
* [Register Client-Callable Wrappers](#Register-client-callable-wrappers)

A Traditional Bridge implementation results in a simple configuration: a runnable DBR (TraditionalBridgeHost.dbr) that listens on standard in/out using the [JSON RPC 2.0 protocol](https://www.jsonrpc.org/specification). 

To use the sample traditional Synergy routines with Traditional Bridge, remove "rem " from the following line in regen.bat, run regen.bat, and build the project. See [Code Generation](../Code-Generation) for information on using regen.bat.

```
rem set ENABLE_BRIDGE_SAMPLE_DISPATCHERS=-define ENABLE_BRIDGE_SAMPLE_DISPATCHERS
```

## Add or Reference Traditional Synergy Routines

Do one or both of the following:

* Add external subroutines and functions to files in the Methods folder of the TraditionalBridge project. Projects created from the harmonycore project template will initially have three examples: AddTwoNumbers.dbl, GetEnvironment.dbl, and GetLogicalName.dbl
* In the TraditionalBridge project, add references to ELBs or OLBs whose routines you want to expose via Harmony Core. You can add references to ELB and OLB projects and to compiled ELBs. See [Referencing ELBs and OLBs](https://www.synergex.com/docs/versions/v111/index.htm#vs/gsChap10Referencingelbolb.htm) in the Synergy/DE documentation for more information. 

## Add OData Resources (Controllers)

For each traditional Synergy routine, add an OData controller to the TraditionalBridgeController.dbl file in the Services.Controllers project. This exposes the traditional Synergy routines as OData resources. For example, `GetAddTwoNumbers`, `GetEnvironment`, and `GetLogicalName` in TraditionalBridgeController.dbl are the methods for the sample routines distributed with the harmonycore template. See [Controllers](../Controllers) for more information.

## Implement Dispatchers

For each traditional Synergy routine, you must add a dispatcher, which is a class that serializes and deserializes parameters. Dispatchers extend the `RoutineStub` class, which has helper routines for serializing and deserializing, exception handling, and logging (see [RoutineDispatcher.dbl](https://github.com/Synergex/HarmonyCore/blob/da120b82f639c13c984281ba9927ac33c86a6111/TraditionalBridge/RoutineDispatcher.dbl) for more information). Put each dispatcher class in a separate file in the Dispatchers folder in the TraditionalBridge project.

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

## Register Dispatchers

Once you have created a dispatcher, you must register it in MethodDispatcher.dbl, which is in the Dispatchers folder in the TraditionalBridge project. This enables the dispatcher to be called. To register a dispatcher, add an `mDispatchStubs.Add()` call in the `MethodDispatcher` constructor. For example:

```
mDispatchStubs.Add("MyRoutine", new MyDispatcher())
```

When you first create a solution from the harmonycore template, the MethodDispatcher.dbl file has three examples of this:

```
mDispatchStubs.Add("AddTwoNumbers",  new AddTwoNumbersDispatcher())
mDispatchStubs.Add("GetEnvironment", new GetEnvironmentDispatcher())
mDispatchStubs.Add("GetLogicalName", new GetLogicalNameDispatcher())
```

## Create Client-Callable Wrappers

For each traditional Synergy routine that you expose through Traditional Bridge, you will need to write a client-callable wrapper in TraditionalBridgeService.dbl, which is in the Services.Controllers project. A client-callable wrapper is a public async method in the `ExternalCallContext` class. Client-callable wrappers return an @Task<T> value, call the traditional Synergy routine, and translate argument types (from the types used in the OData calls to the Synergy types used in the traditional Synergy routine). If a traditional Synergy routine has more than one argument type, the client-callable wrapper must translate each one. The following sections describe these translations:

* Wrapper Code for Primitive Types
* Wrapper Code for Structures
* Wrapper Code for Collections
* Wrapper Code for Optional Parameters

## Wrapper Code for Primitive Data Types

Integer, float, double, string, and decimal data types are translated into underlying Synergy data types on the server side. This means that client-callable wrapper code for these types is very simple. For example:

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
## Wrapper Code for Structures

To support structure arguments in Traditional Bridge, you must have matching [data object](../DataObjects) classes (classes that extend `DataObjectBase`) on the server (traditional Synergy code) and the client (Synergy .NET code). Start by generating the client-side data object classes:

1. Add the structure names to the `set BRIDGE_SRUCTURE=` line in regen.bat, and optionally specify aliases for the structures (see comments in regen.bat for details). For the client side, CodeGen uses the same data object templates used elsewhere in .NET code: ODataMetadata.tpl and ODataModel.tpl.
2. Remove `rem` from the following line in regen.bat: `rem set ENABLE_TRADITIONAL_BRIDGE_GENERATION=YES`
3. If your traditional Synergy routines have optional parameters (see [Wrapper Code for Optional Parameters](#Wrapper-code-for-optional-parameters) below), remove `rem` from the following line in regen.bat: `rem set ENABLE_BRIDGE_OPTIONAL_PARAMETERS=YES` 
4. Run regen.bat to generate the code. 

See [Code Generation](../Code-Generation) for more information. 

Once client-side data object classes are generated, use these classes in the client-side wrapper (`ExternalCallContext` in the example below), in the same way you would pass a primitive argument type. For example, the following passes the Customer data object:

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

## Wrapper Code for Collections

Collection support on the server is currently limited to ArrayList, memory handles, dynamic arrays, and pseudo arrays. This support allows for element types of a collection to be primitives, Synergy structures, or data objects. For example: 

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

## Wrapper Code for Optional Parameters

For optional parameters, Traditional Bridge supports the primitive arguments a, d, i, and n. This approximates the type support for xfNetLink COM. Traditional Synergy code written for xfNetLink COM access frequently uses optional parameters, so if your code was originally written for xfNetLink COM, you may need to add code for optional parameters. The following example shows how this is done:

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

## Register Client-Callable Wrappers

To make use of client-callable wrappers, you must register them during startup—i.e., by adding code like the following to the StartupCustom.dbl file. In this example, `ExternalCallContext` is registered because that is the name used for the client-callable wrapper examples in this topic. Replace it with the name of your client-callable wrappers.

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

This code is called by generated code from Startup.dbl.


## Updating library code and templates
{{TODO}}