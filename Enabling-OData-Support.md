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


***
If you are working the **Creating a Basic Solution** tutorial, continue with [Configuring Self Hosting](Configuring-Self-Hosting)
***
