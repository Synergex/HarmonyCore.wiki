### SFWINIPATH
If you have set SWFINIPATH in your environment prior to the Synergy Runtime Library (synrnt) getting loaded, it will load the contents of your synergy.ini file.

### Appsettings
.Net core applications commonly use .json files for configuration. Microsoft documents their approach to configuration here [Configuration](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/) Harmony Core makes use of this configuration system and by default the templates extend it to deal with setting environment variables. An example appsettings.json would look like this.
```
{
  "AppSettings": {
    "EnvironmentVariables": [
      {
        "Name": "HARMONY_LOG_LEVEL",
        "Value": "2"
      }
    ]
  }
}
```

Code using the provided templates keeps these environment variables current, if changes are made to them during the run-time of the application it will be applied to the running process by the Aspnetcore Configuration system.

One of the major advantages of this configuration system is that it's hierarchical. If you have an appsettings.json file it will have its values superceded by an appsettings.Development.json file if you're application is currently being run in a 'Development' environment. More about configuring Environments can be seen here [Environments](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments).

### SelfHostEnvironment/UnitTestEnvironment
These generated files exist to prepare the environment for your running application and unit tests respectively. `SelfHostEnvironment.setLogicals` has been generated with the set of logicals and file names that have been specified in the `Files` section of your repository. It will search upwards from the current working directory looking for the folder name specified in the DATA_FOLDER user token. Codegen documentation for user tokens is available [here](http://codegen.synergex.com/help/). The short description is that UserDefinedTokens.tkn has an XML looking tag that allows you to change the name of the folder you're searching for. By default it will be SampleData. 
