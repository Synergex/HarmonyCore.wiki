![Harmony Core Logo](images/logo.png)

# Setting Environment Variables
Synergy applications frequently use environment variables (which we sometimes refer to as logical names) for various purposes, not least of which is to locate the application data files. These environment variables can be set in a variety of ways:

* Via code in the SelfHostEnvironment class
* Via the appsettings.json file
* Via SFWINIPATH and the synergy.ini file (on Windows)

## Environment Variables via SelfHostEnvironment
When you generate a self-hosting environment, one of the source files that gets created is SelfHostEnvironment.dbl. This file contains a class that has code to prepare the hosting environment for your web services application.

The class defines two main public methods named `Initialize` and `Cleanup`. Code in `Initialize` is used to initialize the environment during service startup, and code in `Cleanup` called during service shutdown.

The `Initialize` method, calls a private method named `setLogicals`, and the purpose of the code in that method is to generate a list of all of the environment variables that are used in the file specifications of all of the data files being exposed by your web services and check if each of them has a defined value in the environment. If any of the environment variables are found not to be set to a value then they are defined as pointing to the `SampleData` folder.

By the way, the name of the default folder is in turn defined by a user-defined token in the file `UserDefinedTokens.tkn` (in the main solution directory), like this:

```
  <DATA_FOLDER>SampleData</DATA_FOLDER>
```

Note that if you generate unit tests then there is a generated file called UnitTestEnvironment.dbl that performs the same functions for your unit testing environment.

### Customizing SelfHostEnvironment

If you want to customize the way that the SelfHostEnvironment code sets environment variables then you can do so by adding a partial class and implementing one or more partial methods.

To add custom code to override the setting of environment variables, we suggest adding a source file named `SelfHostEnvironmentCustom.dbl` to the project, defining a partial class, and then implementing the partial method `SetLogicalsCustom`, like this:

```
  namespace Services.Host

      ;;; <summary>
      ;;; Code to customize the self hosting environment.
      ;;; <summary>
      public partial static class SelfHostEnvironment

          ;;; <summary>
          ;;; Code to set custom values for data access environment variables.
          ;;; This method will be called BEFORE environment variables
          ;;; are defaulted to the SampleData folder.
          ;;; <summary>
          ;;; <param name="logicals">A list of the environment variables to set.</param>
          partial static method SetLogicalsCustom, void
              required in logicals, @List<string>
          proc
              
          endmethod

      endclass

  endnamespace
``` 
As you can see, when we call your partial method we pass to you a collection of the names of all of the environment variables that are required for data file location. You can then add whatever code you need to determine the required values for each of those logical names, and use XCALL SETLOG to set those values.

The partial `SetLogicalsCustom` method is called before the standard `setLogicals` method, so if you set values for the environment variables, we will detect that a value has already been set and will not overwrite your value.

There are two other partial methods that can be used to customize the environment, as follows:

```
  namespace Services.Host

      public partial static class SelfHostEnvironment

          ;;; <summary>
          ;;; Code to perform custom initialization.
          ;;; This method will be called AFTER standard initialization code.
          ;;; <summary>
          partial static method InitializeCustom, void
          proc
              
          endmethod

          ;;; <summary>
          ;;; Code to perform custom cleanup.
          ;;; This method will be called AFTER standard cleanup code.
          ;;; <summary>
          partial static method CleanupCustom, void
          proc
              
          endmethod

      endclass

  endnamespace
```

## Environment Variables from appsettings.json

Environment variable settings in an appsettings.json file are used at runtime. See [appsettings.json](#appsettingsjson-files) below.

Harmony Core, like many .NET Core applications, uses configuration settings in appsettings.json files. The `Startup` class that’s generated for a Harmony Core web service turns settings in appsettings.json into logicals. For example, the following code from an appsettings.json file sets HARMONY_LOG_LEVEL to 2:

```
{
  "AppSettings": {
    "EnvironmentVariables": [
      {
        "Name": "HARMONY_TOKEN_DURATION",
        "Value": "1"
      },
      {
        "Name": "HARMONY_LOG_LEVEL",
        "Value": "2"
      }
    ]
  }
}
```
If a setting in appsettings.json is changed while your web service is running, the corresponding environment setting is automatically updated via the ASP.NET Core configuration system without requiring the web service to be restarted. 
One of the primary advantages to using appsettings.json is that you can have more than one of these files. For example, if you have an appsettings.json file, its settings will be superseded by an appsettings.Mydevelopment.json file if your application is run in a “Mydevelopment” environment. For information on environments, see [Microsoft’s documentation on environments in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments), and for more information on appsettings.json files, see [Microsoft Documentation on ASP.NET configuration](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/).

## Environment Variables via SFWINIPATH and synergy.ini

If the Synergy environment variable [SFWINIPATH](https://www.synergex.com/docs/evso/evsoChap1SFWINIPATH.htm) is set in your environment before the [Synergy Runtime library](https://www.synergex.com/docs/sdi/gsChap7Synergynetrequirements.htm) is loaded for your web service, settings in the [synergy] and [colors] sections of the specified synergy.ini file will be used for the web service.