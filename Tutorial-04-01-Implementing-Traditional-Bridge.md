![Harmony Core Logo](images/logo.png)

# Tutorial 4: Implementing Traditional Bridge 


***
**IMPORTANT: THIS TUTORIAL IS AN INCOMPLETE WORK-IN-PROGRESS.**
**PLEASE DO NOT ATTEMPT TO FOLLOW THIS TUTORIAL UNTIL THIS BANNER IS REMOVED!**
***

[Traditional Bridge](Traditional-Bridge) enables you to expose traditional Synergy external routines (subroutines and functions) via web service endpoints that are part of a Harmony Core service.

If you used the [harmonydemo](Solution-Templates#the-harmonydemo-template) solution template to create a fully-configured demo solution, that solution will already contain a configured and working `TraditionalBridge` example. In this case, you won't be able to follow this tutorial, though you could still read through it as a way of understanding the code that you already have in your solution.

But if you used the [harmonycore](Solution-Templates#the-harmonycore-template) solution template to create your Harmony Core solution, your solution will not contain any Traditional Bridge components, and this tutorial will walk you through adding a sample Traditional Bridge environment to the solution.

## Traditional Bridge Components

Traditional Bridge is comprised of several component parts:

* Traditional Synergy library code
  * This code is primarily concerned with dealing with the sending and receiving of messages via the [Dynamic Call Protocol](Dynamic-Call-Protocol), dealing with the serialization and deserialization of JSON data, and providing you with useful helper methods to allow you to receive and return parameters and return values on the traditional Synergy side.
  * You must initially obtain this code from GitHub when you first introduce Traditional Bridge into your environment.
  * https://github.com/Synergex/HarmonyCore/tree/master/TraditionalBridge
  * Once you have the code you can use the Harmony Core [Project Upgrade Tool](Updating-Harmony-Core) to help you ensure that you have the correct version of the code to match your Harmony Core version, and to keep the code up to date.

* .NET Core Library code
  * This code is also primarily concerned with dealing with the sending and receiving of messages via the [Dynamic Call Protocol](Dynamic-Call-Protocol), dealing with the serialization and deserialization of JSON data, and providing you with useful helper methods to allow you to receive and return parameters and return values on the .NET Core side.
  * This code is built into the binary Harmony Core code that you receive from NuGet.

* CodeGen templates
  * Various templates that can be used to generate various kinds of useful content, both on the traditional Synergy and Synergy .NET sides.
  * Most of these templates are related to xfServerPlus migration, but some may be useful when manually creating solutions, particularly if complex types (records) are being passed around between environments.
  * You must initially obtain these templates from GitHub when you first introduce Traditional Bridge into your environment
  * https://github.com/Synergex/HarmonyCore/tree/master/Templates/TraditionalBridge
  * https://github.com/Synergex/HarmonyCore/tree/master/Templates/SignalR
  * Once you have the templates you can use the Harmony Core [Project Upgrade Tool](Updating-Harmony-Core) to help you ensure that you have the correct version of the templates to match your Harmony Core version, and to keep the templates up to date.

## Implementing Traditional Bridge

There are two ways to implement Traditional Bridge, and depending on your requirements, you may need to use one, or the other, or both. These two ways are:

* Manual implementation
  * Manually create projects and add code to build up a Traditional Bridge environment.
  * Pull in Traditional Bridge library code from GitHub
  * Use hand-written code to create and expose traditional Synergy business logic.

* [xfServerPlus Migration](Tutorial-05-01-xfServerPlus-Migration)
  * Use CodeGen to generate a Traditional Bridge environment based on xfServerPlus methods defined in a `Synergy Method Catalog`.

This tutorial follows the manual implementation method, and the [xfServerPlus Migration](Tutorial-05-01-xfServerPlus-Migration) method will be covered by an alternate tutorial.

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