![Harmony Core Logo](images/logo.png)

# Required Tools

For Harmony Core development you will need the following components installed on a Windows development machine:

* [Visual Studio](https://visualstudio.microsoft.com/downloads) 2019 or later with all updates applied.

* [.NET Core SDK](https://www.microsoft.com/net/download) 3.1.200 or higher.
  * To determine which version of the .NET Core SDK is on your machine, enter the following at a Windows command prompt:
    ```
    dotnet --version
    ```

* [.NET Framework Runtime](https://dotnet.microsoft.com/download) 4.7.2 or higher

* [Synergy/DE](https://www.synergex.com/current-version) 11.1.1 or higher
  * Synergy/DE 32-bit and 64-bit
  * [Synergy DBL Integration for Visual Studio](https://www.synergex.com/development-tools/) (SDI)
  * We recommend using the very latest version of all Synergy products at all times.

* [CodeGen](https://github.com/Synergex/CodeGen/releases).
  * Always use the latest version of CodeGen for Harmony Core development.
  * See the [CodeGen documentation](http://codegen.synergex.com/help/) for information on installing and updating CodeGen. 
  * To determine which version of CodeGen is on your machine, enter the following at a Windows command prompt:
    ```
    codegen -checkversion
    ```
* [Harmony Core Solution Templates](Solution-Templates#installing-the-templates)
  * These templates make it easy to get up and running quickly within a recommended pre-configured development environment.
  * Ensure you have the latest templates installed by running this command:
    ```
    dotnet new -i Harmony.Core.ProjectTemplates
    ```

* [Harmony Core Solution Upgrade Tool](Updating-Harmony-Core#obtaining-the-upgrade-tool)
  * A command-line tool to make it easy to upgrade existing Harmony Core projects to the latest version of Harmony Core, as well as the latest version of other dependant assemblies.


  * To find out if you have the tool installed, use this command and look for harmony.core.clitool:
    ```
    dotnet tool list -g
    ```

  * If you don't have the tool installed, download and install it with this command:
    ```
    dotnet tool install -g Harmony.Core.CliTool 
    ```

  * If you do have the tool installed, check for and install any updated version with this command:
    ```
    dotnet tool update -g Harmony.Core.CliTool
    ```

* [SSL Certificate](SSL-Certificate)
  * Harmony Core web services are exposed via the HTTPS protocol, so you will need an SSL certificate to install on your web server.
  * For development, .NET Core provides a way to create, install and trust a "self-signed certificate". You will be walked through configuring this when you read the [SSL Certificate](SSL-Certificate) topic.

* Internet access
  * Initially required to download NuGet packages.

## Other Recommended Tools

The following tools are also recommended, but not required:

### HTTP Testing Tool

* A popular tool for developers to interact with and test HTTP-based services.
  * [Postman](https://www.getpostman.com)

### Browser JSON Formatting Tools

* Google Chrome
  * An extension that formats and color-codes JSON data viewed in Chrome
    * [JSON Viewer](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh)

* Microsoft Edge (new Chromium Based version, aka "Edgeium")
  * An extension that formats and color-codes JSON data viewed in Microsoft Edge
    * [JSON Beauty Formatter](https://microsoftedge.microsoft.com/addons/detail/gnkhollmadkeccnogckigfedoomffpjd)

***
> Next topic: [Solution Templates](Solution-Templates)
***
