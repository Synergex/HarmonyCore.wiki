![Harmony Core Logo](images/logo.png)

# Required Tools

For Harmony Core development, you must have the following on a Windows development machine:

* [Visual Studio](https://visualstudio.microsoft.com/downloads/) 2019 or 2017 (version 15.8 or higher)
* [.NET Core SDK](https://www.microsoft.com/net/download) 2.2 or higher. To determine which version of the .NET Core SDK is on your machine, enter the following at a Windows command prompt: `dotnet --version`
* [.NET Framework Runtime](https://dotnet.microsoft.com/download) 4.7.2 or higher
* [Synergy/DE](https://www.synergex.com/current-version) 10.3.3g or higher (both 32-bit and 64-bit) and [Synergy DBL Integration for Visual Studio (SDI)](https://www.synergex.com/development-tools/). If your development machine has SDI version 11.1.1 or higher, see [Updating the Build NuGet Package for SDI 11](#updating-the-build-nuget-package-for-sdi-11) below.
* [CodeGen](https://github.com/Synergex/CodeGen/releases); always use the latest version of CodeGen for Harmony Core. See the [CodeGen documentation](http://codegen.synergex.com/help/) for information on installing and updating CodeGen. To determine which version of CodeGen is on your machine, enter the following at a Windows command prompt: `codegen -checkversion`
* Internet access (required to download Harmony Core NuGet Packages)

See [Environment Setup](Environment-Setup) for information on installing and trusting an SSL developer certificate and installing the Harmony Core project templates, which are also required. 

The following are recommended:

* [Postman](https://www.getpostman.com), a popular tool for interacting with (e.g., testing) HTTP-based services 
* [JSON Viewer](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh), a Chrome extension that formats and color-codes JSON data viewed in Chrome

### Updating the Build NuGet Package for SDI 11
If your development machine has SDI 11.1.1 or higher, projects in Harmony Core solutions that reference the Synergex.SynergyDE.Build NuGet package must reference version 11.0.1001.2651 or higher of that package. And note that if you update this NuGet package for a project in a Harmony Core solution, you must update the package for all projects in the solution.

Additionally, if the Harmony Core solution has a repository project that is referenced by a traditional Synergy project (e.g., a Traditional Bridge project)and you get a "'GetPrototypes' does not exist" error when you attempt to build the Traditional Bridge project, you may need to edit the .synproj file for the repository project, manually changing all Synergex.SynergyDE.Build specifications in the file to the updated version of the package.

For example, if a repository project's .synproj file has Build specifications with  
``` 
...\.nuget\packages\synergex.synergyde.build\11.0.1001.2586\build\rps...
```
change the version number in these specifications to the updated version of the package. E.g., if the updated version is 11.1.1020.2685, change these specifications to
```
...\.nuget\packages\synergex.synergyde.build\11.1.1020.2685\build\rps...
```
