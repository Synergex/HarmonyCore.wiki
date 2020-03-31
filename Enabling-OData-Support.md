![Harmony Core Logo](images/logo.png)

# Enabling OData Support

Before you can start really implementing your RESTful API by choosing to add various types of endpoints, etc., you first need to get various pieces of "scaffolding" code in place to support a basic OData environment.

As you probably already know, data-centric Harmony Core OData services rely heavily on the automatic generation of code, and that code generation is based on three things:

1. Information about your data structures and files, obtained from your repository.
2. Information about how to do certain things, pre-defined in various CodeGen template files.
3. Information from the developer about what their goals and objectives are, via logic defined in a batch file.

When designing Harmony Core we defined various options that developers can pick and choose from in order to produce a RESTful web service that meets their needs. Assuming that an appropriate repository is in place, the developer has to provide two types of information:

1. Which repository (data) structures are to be exposed by the RESTful web service.
2. Which Harmony Core options are to be used.

The developer currently expresses these choices by editing a code generation batch file named `regen.bat`.

Note that we are currently working on a software utility to replace the regen.bat file, but it's not yet ready for prime-time use.

## Selecting the Structure(s) to Include

In Solution Explorer, double-click on `Solution Items\regen.bat` to edit the file. If you scroll down around 30 lines or so you will see a section of code that looks like this:

```
rem =========================================================================
rem Specify the names of the repository structures to generate code from:

set DATA_STRUCTURES=
set DATA_ALIASES=%DATA_STRUCTURES%
set DATA_FILES=%DATA_STRUCTURES%

set FILE_STRUCTURES=%DATA_STRUCTURES%
set FILE_ALIASES=%DATA_ALIASES%
set FILE_FILES=%DATA_FILES%

```

This is where you get to specify the names of the repository STRUCTURES associated with the data that you want your RESTful web services to expose. Notice that of the six environment variables being set here, all but the first have default values. This is because we are making several assumptions about the state of the "typical" repository, if there is such a thing.

We're assuming that your data STRUCTURES have meaningful names, in other words, names that make sense to use in the URLs of a RESTful web service. For example, the name CUSTOMERS will probably work reasonably well as it is relatively obvious what the name refers to, whereas CTMMST is not so obvious.

We're also assuming that each STRUCTURE is assigned to exactly one FILE definition and that the name of that FILE definition is the same as the name of the STRUCTURE.

If these assumptions are correct, as indeed they are for the Harmony Core sample repository, then all you need to do is list the structures that you want to use, separated by spaces, 
in the DATA_STRUCTURES environment variable.

In the file, specify the names of five repository structures, like this:

```
set DATA_STRUCTURES=CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS
```

## Selecting Options for a Basic OData Environment


## Generating the Initial Code


## Adding the Code to Projects


## Building the Service


***
If you are working the **Creating a Basic Solution** tutorial, continue with [Configuring Self Hosting](Configuring-Self-Hosting)
***
