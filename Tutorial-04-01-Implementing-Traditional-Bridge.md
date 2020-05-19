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

* [xfServerPlus Migration](Tutorial-05-01-xfServerPlus-Migration)
  * Using CodeGen to generate a Traditional Bridge environment based on xfServerPlus methods defined in a `Synergy Method Catalog`.

This tutorial uses the manual implementation method, but the [xfServerPlus Migration](Tutorial-05-01-xfServerPlus-Migration) method will be covered by an alternate tutorial.

On the traditional Synergy side, the steps will be:

* [Add a Traditional Bridge Project](Tutorial-04-02-Add-Traditional-Bridge-Project)
* [Add Traditional Bridge Library Code](Tutorial-04-03-Add-Traditional-Bridge-Library-Code)
* [Add Traditional Bridge Routines](Tutorial-04-04-Add-Traditional-Bridge-Routines)
* [Add Dispatcher Classes](Tutorial-04-05-Add-Dispatcher-Classes)
* [Add Main Dispatcher Class](Tutorial-04-06-Add-Main-Dispatcher-Class)
* [Add Traditional Bridge Host](Tutorial-04-07-Add-Traditional-Bridge-Host)

And on the .NET Core side, the steps will be:

* [Add Helper Service Class](Tutorial-04-08-Add-Helper-Service-Class)
* [Add Controller Class](Tutorial-04-09-Add-Controller-Class)
* [Configure Traditional Bridge Environment](Tutorial-04-10-Configure-Traditional-Bridge-Environment)
* [Test Traditional Bridge](Tutorial-04-11-Test-Traditional-Bridge)

***
> Next topic: [Add Traditional Bridge Project](Tutorial-04-02-Add-Traditional-Bridge-Project)
***