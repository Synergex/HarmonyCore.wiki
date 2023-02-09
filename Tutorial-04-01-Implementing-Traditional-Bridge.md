![Harmony Core Logo](images/logo.png)

# Tutorial 4: Implementing Traditional Bridge 

[Traditional Bridge](Traditional-Bridge) is a Harmony Core technology that allows you to execute traditional Synergy code (subroutines and functions) during the execution of .NET-based web service endpoints. In some cases, a traditional Synergy routine may provide all the business logic necessary to service an entire web service endpoint. But in other cases, the traditional Synergy routine may simply provide supporting functionality, contributing towards some greater functionality.

If you used the [harmonydemo](Solution-Templates#the-harmonydemo-template) solution template to create a fully-configured demo solution, that solution will already contain a configured and working Traditional Bridge example (a "TraditionalBridge" project). In that case, you won't be able to follow the steps in this tutorial, though you can still read through it to understand the code you already have in your solution.

But if you used the [harmonycore](Solution-Templates#the-harmonycore-template) solution template to create your Harmony Core solution, your solution will not contain any Traditional Bridge components, and this tutorial will walk you through adding a sample Traditional Bridge environment to the solution.

## Traditional Bridge Components

Traditional Bridge is made up of several parts, which are added to your solution when you use the `Add Traditional Bridge` feature of the Harmony Core GUI tool (which you will do later in this tutorial). This feature adds a project named TraditionalBridge to your solution, along with the following components. Once you've used this feature to add Traditional Bridge to your solution, you can use the Harmony Core Project Upgrade Tool to keep the Traditional Bridge components up to date. 

* Traditional Synergy library code

  This code is primarily concerned with sending and receiving messages via the [Dynamic Call Protocol](Dynamic-Call-Protocol), serializing and deserializing JSON data, and providing you with useful helper methods for receiving and returning parameters, as well as returning values on the traditional Synergy side.

  * https://github.com/Synergex/HarmonyCore/tree/master/TraditionalBridge

* .NET Core library code

  This code binary Harmony Core code in a NuGet package and is also concerned with sending and receiving of messages via the [Dynamic Call Protocol](Dynamic-Call-Protocol), serializing and deserializing JSON data, providing you with useful helper methods for receiving and returning parameters, and returning values, but on the .NET Core side.

* CodeGen templates

  Various CodeGen templates are used to generate various kinds of useful content, both on the traditional Synergy side and the Synergy .NET side. Most of these templates are related to xfServerPlus migration, but some may be useful when manually creating solutions, particularly if complex types (records) are being passed around between environments.

  * https://github.com/Synergex/HarmonyCore/tree/master/Templates/TraditionalBridge
  * https://github.com/Synergex/HarmonyCore/tree/master/Templates/SignalR

## Implementing Traditional Bridge

There are two ways to implement Traditional Bridge. Depending on your requirements, you may need to use one or the other, or both:

* xfServerPlus Migration
  * Use CodeGen to generate an entire Traditional Bridge environment based on xfServerPlus methods defined in a Synergy method catalog.

* Custom implementation
  * On the traditional Synergy side, the steps will be:
    * [Add a Traditional Bridge project](Tutorial-04-02-Add-Traditional-Bridge-Project) and [Traditional Bridge library code](Tutorial-04-03-Add-Traditional-Bridge-Library-Code) by using the `Add Traditional Bridge` feature in the Harmony Core GUI tool.
    * [Add traditional Synergy routines](Tutorial-04-04-Add-Traditional-Bridge-Routines).
    * [Add dispatcher classes](Tutorial-04-05-Add-Dispatcher-Classes).
    * [Add a main dispatcher class](Tutorial-04-06-Add-Main-Dispatcher-Class).
    * [Add a Traditional Bridge host](Tutorial-04-07-Add-Traditional-Bridge-Host).
  * On the .NET Core side, the steps will be:
    * [Add a helper service class](Tutorial-04-08-Add-Helper-Service-Class).
    * [Add a controller class](Tutorial-04-09-Add-Controller-Class).
    * [Configure the Traditional Bridge environment](Tutorial-04-10-Configure-Traditional-Bridge-Environment).
    * [Test Traditional Bridge](Tutorial-04-11-Test-Traditional-Bridge).

This tutorial follows the custom implementation method. The [xfServerPlus Migration Tutorial](Tutorial-06-01-xfServerPlus-Migration) is coming soon.

## Before Getting Started

Before you start this tutorial, make sure you have the latest version of the [Harmony Core Upgrade Tool](Updating-Harmony-Core#obtaining-the-upgrade-tool) installed.

***
> Next topic: [Add Traditional Bridge Project](Tutorial-04-02-Add-Traditional-Bridge-Project)
***