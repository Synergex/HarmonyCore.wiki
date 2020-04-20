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

## Examining the Code


## Making the Code Available as a Service

In order for the custom Primary Key Factory to become available and active in the environment at runtime, it is necessary to provide some custom code that will be executed as your Harmony Core service starts up.

Harmony Core has many extensibility points and one of the patterns that we frequently use to allow you to plug in custom code is to make use of `partial classes` and `partial methods`. You will use one of those extensibility points now. Essentially what you are about to do is add some custom code into the `Startup.ConfigureServices` method, but without having to edit the source file that contains the actual method (Startup.dbl) because that file is code-generated.

If you were to edit the actual file, your changes would be lost the next time that code is re-generated for the project. By providing the custom code in a partial method in a partial class, you overcome that problem.

1. In the Visual Studio Solution Explorer, right-click on the `Services` project and select `Add > Class`.

2. In the `Add New Item - Services` dialog, set the name of the new file to `StartupCustom.dbl` then click the `Add` button.

The new class should look like this:

```
import System
import System.Collections.Generic
import System.Text

namespace Services

    public class StartupCustom
	
    endclass

endnamespace
```

3. Change the statement that declares the name of the class by adding the `partial` keyword, and change the name of the class to `Startup` like this:

```
public partial class Startup
```

4. Add the following code between the class and endclass statements, to declare the partial method:

```
partial method ConfigureServicesCustom, void
    services, @Microsoft.Extensions.DependencyInjection.IServiceCollection
proc

endmethod
```

The final step is to tell Harmony Core about the existence of your custom primary key factory class so that it can start using it.

5. Add two additional import statements near the top of the file:

```
import Harmony.Core.Interface
import Microsoft.Extensions.DependencyInjection
```

6. And finally, add the following code to the new partial method that you recently added:

```
services.AddScoped<IPrimaryKeyFactory,PrimaryKeyGenerator>()
```

The code in your source file should now look like this:

```
import System
import System.Collections.Generic
import System.Text
import Harmony.Core.Interface
import Microsoft.Extensions.DependencyInjection

namespace Services

    public partial class Startup
	
        partial method ConfigureServicesCustom, void
            services, @IServiceCollection 
        proc
            services.AddScoped<IPrimaryKeyFactory,PrimaryKeyGenerator>()
        endmethod
        
    endclass

endnamespace
```

7. Save the changes to the source file.

8. Right-click on the `Services` project and select `Build`. Check the `Output` window to ensure that the build was successful.

```
1>------ Build started: Project: Services, Configuration: Debug Any CPU ------
========== Build: 1 succeeded, 0 failed, 4 up-to-date, 0 skipped ==========
```

Your service now includes a custom primary key factory class that is capable of generating appropriate primary key values for the five data files that are exposed by your service.

***
> Next topic: [Adding Create Endpoints](Adding-Create-Endpoints)
***
