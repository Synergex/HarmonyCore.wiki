![Harmony Core Logo](images/logo.png)

# Environment Setup

This document describes the various things that you need to have in place in order to perform basic development with the Harmony Core framework.

## Verifying your .NET Core SDK Version

Before attempting to develop with Harmony Core you should verify the version of the installed .NET Core SDK. Harmony Core development requires at least version 3.1 of the SDK. 

Open a Command Prompt and type the following command:

```
    dotnet --version
```

You should see a response similar to this:

```
    C:\>dotnet --version
    3.1.200
```

If you don’t get a response, or if you see a version number lower than 3.1 then you don’t have the required SDK and you must remedy that. You can download the .NET Core SDK from https://www.microsoft.com/net/download

## Creating an HTTPS Developer Certificate

Harmony Core defaults to requiring HTTPS communication between consumers and the Harmony Core service, and to be able to use HTTP on a local development system it is necessary to obtain, install and trust an HTTPS certificate. Most development systems use a "self-signed" certificate for this purpose, and fortunately, the .NET Core SDK now has tooling to make the creation, installation and trusting of such a certificate very easy.

In a command prompt window, execute the following command to generate and install a self-signed HTTPS certificate on your local system:
```
    dotnet dev-certs https
```
You may see a message saying “A valid HTTPS certificate is already present”. If so, no problem, you already have a certificate.

### Trusting the HTTPS Developer Certificate

Having created a self signed HTTPS certificate the next step is to register the certificate as trusted on your local system.

Execute the following command:

```
    dotnet dev-certs https --trust
```

If no certificate was previously trusted then you’ll see a confirmation dialog, and should click the `Yes` button to trust the certificate.

![Certificate trust](images/CertificateTrust.png)

If your developer certificate is already trusted you will see a message similar to this:
```
    A valid HTTPS certificate is already present.
```
In this case, no further action is needed.

### Removing the HTTPS Certificate

If at any time you wish to remove the self-signed HTTPS certificate from your system, you can do so by executing the following command:

```
    dotnet dev-certs --clean
```

## Installing the Harmony Core Project Templates

The easiest way to get started with Harmony Core development is to download and install a project template that can be used to create pre-configured Harmony Core development environments.

The template is provided via a NuGet package [Harmony.Core.ProjectTemplates](https://www.nuget.org/packages/Harmony.Core.ProjectTemplates). 

Type the following command to download and install the template:

```
    dotnet new -i Harmony.Core.ProjectTemplates
```

You can verify that the template has been installed by typing:

```
    dotnet new --list
```
You will see a list of installed project templates, and you should see at least three Synergy templates listed:

```
Synergy EF Provider Solution                      efprovider               Synergy           Solution
Harmony Core Starter Solution                     harmonycore              Synergy           Solution
Harmony Core Demo Solution                        harmonydemo              Synergy           Solution
```
If you want to know more about these, refer to [Project Templates](Project-Templates)

### Removing the Harmony Core Project Template

Should you ever wish to remove the Harmony Core project template from your system, you can do so by typing the following command:

```
    dotnet new -u Harmony.Core.ProjectTemplates
```

## Recommended Chrome Plugin

A convenient way to test the GET operations of a REST API is simply to use a web browser and type in the URL of the operation that you wish to exercise. But most web browsers don't do a great job of rendering JSON data in a way that is easy for a human to read.

If you use the popular [Google Chrome](https://www.google.com/chrome/index.html) browser then there are several [JSON Chrome Extensions](https://chrome.google.com/webstore/search/JSON) that improve how JSON data is rendered within the browser. This can make testing of GET operations in the browser a much more pleasant experience.

In particular, one such extension that we have used and can recommend is [JSON Viewer](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh).
