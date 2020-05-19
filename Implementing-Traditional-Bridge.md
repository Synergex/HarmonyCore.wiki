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

On the traditional Synergy side, the steps will be:

* Add a Traditional Bridge Project
* Add Traditional Bridge Library Code
* Add Traditional Synergy Routines
* Add Dispatcher Classes
* Add Main Dispatcher Class
* Add Traditional Bridge Host

And on the .NET Core side, the steps will be:

* Add a Helper Service Class
* [Register Client-Callable Wrappers](#Register-client-callable-wrappers)
* [Add OData Resources (Controllers)](#Add-odata-resources-controllers) 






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

## Add OData Resources (Controllers)

For each traditional Synergy routine, add an OData controller to the TraditionalBridgeController.dbl file in the Services.Controllers project. This exposes the traditional Synergy routines as OData resources. For example, `GetAddTwoNumbers`, `GetEnvironment`, and `GetLogicalName` in TraditionalBridgeController.dbl are the methods for the sample routines distributed with the harmonycore template. See [Controllers](../Controllers) for more information.

