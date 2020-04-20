![Harmony Core Logo](images/logo.png)

# Adding a Primary Key Factory Class

A primary key factory class is a class that is responsible for providing appropriate primary key values for new entities created when a client initiates a create operation by performing an HTTP POST to the main collection endpoint of an entity.

It is your job as a developer to provide whatever custom code is necessary to determine the appropriate primary key value for the entity being created. Frequently, as in the example that we will follow here, those primary key values are determined by reading the "next available" value from some application configuration file, but that is not a requirement.

The Harmony Core framework provides most of the "plumbing" code to make all of this happen, that code is provided in a class named `Harmony.Core.FileIO.RecordPrimaryKeyFactory`. Your primary key factory method will inherit from that class, and then provide custom code by overriding various methods in the parent class.

## Add the Factory Class

1. In the Visual Studio Solution Explorer, right-click on the `Services` project and select `Add > Class`.
2. In the `Add New Item - Services` dialog, set the name of the new file to `PrimaryKeyGenerator.dbl` then click the `Add` button.

The new class should look like this:

```
import System
import System.Collections.Generic
import System.Text

namespace Services

    public class PrimaryKeyGenerator
	
    endclass

endnamespace
```

## Copy In Sample Code

When you started this tutorial you created your development solution based on a project template named `harmonycore`, that provides a pre-configured project hierarchy but without any pre-existing code. You may remember that there is also a project template named `harmonydemo` that provides a fully implemented environment, and includes a pre-configured Primary Key Factory class. To save some time, you will be importing that same class into your project.

1. Open this link in a new tab in your web browser 

   https://raw.githubusercontent.com/Synergex/HarmonyCore/master/Services/PrimaryKeyGenerator.dbl

2. Select and copy all of the displayed code

3. In Visual Studio, select all of the code in the new source file that you recently added, and replace it with the code copied from the web page.

4. Save the changes to the source file.

5. Right-click on the `Services` project and select `Build`. Check the `Output` window to ensure that the build was successful.

```
1>------ Build started: Project: Services, Configuration: Debug Any CPU ------
========== Build: 1 succeeded, 0 failed, 4 up-to-date, 0 skipped ==========
```

## Examine the Constructor Method


## Examine the IncrementKeyImplementation Method


## Examine the CommitImplementation Method


## Examine the the Abort Method




***
> Next topic: [Adding Create Endpoints](Adding-Create-Endpoints)
***
