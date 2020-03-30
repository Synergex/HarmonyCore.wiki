![Harmony Core Logo](images/logo.png)

# Synergy Logical Names

Web applications created from the [harmonycore template](Development-Solution) use Synergy logicals (environment variables) in the following ways:

* If SFWINIPATH is set, synergy.ini settings are automatically applied when the Synergy Runtime Library is loaded for your web service. See [SFWINIPATH](#sfwinipath) below.
* Environment variable settings in an appsettings.json file are used at runtime. See [appsettings.json](#appsettingsjson-files) below.
* The Harmony Core files that prepare the runtime environment for web hosting and unit testing automatically include environment variable settings used in repository file definitions. See [SelfHostEnvironment and UnitTestEnvironment](#selfhostenvironment-and-unittestenvironment) below.

### SFWINIPATH
If the Synergy environment variable [SFWINIPATH](https://www.synergex.com/docs/evso/evsoChap1SFWINIPATH.htm) is set in your environment before the [Synergy Runtime library](https://www.synergex.com/docs/sdi/gsChap7Synergynetrequirements.htm) is loaded for your web service, settings in the [synergy] and [colors] sections of the specified synergy.ini file will be used for the web service.

### appsettings.json files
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

### SelfHostEnvironment and UnitTestEnvironment
SelfHostEnvironment.dbl and UnitTestEnvironment.dbl are generated files that prepare the hosting environment for your web application and unit tests. The `setLogicals` methods for `SelfHostEnvironment` and `UnitTestEnvironment` are generated with settings for file definitions in the repository for your data files. The web service will use data files with the specified names in the first folder it encounters with the name specified by the `DATA_FOLDER` setting (a user token set in UserDefinedTokens.tkn). For more information on tokens, see [CodeGen documentation](http://codegen.synergex.com/help/). 