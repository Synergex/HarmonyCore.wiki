![Harmony Core Logo](images/logo.png)

**IMPORTANT:** The documentation produced by the feature discussed here is Swagger UI documentation in the form of static YAML files that were code generated using a CodeGen template. This form of documentation does contain basic and accurate information but does have limitations when compared to other available sources of documentation.

If you chose to enable [API Versioning](API-Versioning) for your web service (which we strongly recommend for ALL services) then your service will also get Swagger UI documentation of a different type. In this scenario, the documentation is automatically generated at runtime, based on your exposed services, and is much more complete than manually generated documentation.

Note that the `API Documentation` and `API Versioning` features are mutually exclusive, only one of these features should be enabled, and we strongly recommend that you use [API Versioning](API-Versioning)

# Generating API Documentation

Every good web API includes documentation to assist developers in understanding how to interact with the service, and in many cases the documentation is interactive, allowing a developers to actually exercise the service in real time to experience how it service works.

A set of open source tools named [Swagger](https://swagger.io/) has emerged as a popular way of designing, modelling, building and documenting REST APIs.

For ASP.NET Web API there is a toolset called [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle.AspNetCore) that is able to parse the WebAPI controllers and data models and automatically generate the swagger data necessary to generate a Swagger UI. Unfortunately that toolset doesn’t currently work well with OData services, although it appears that the developers are working on that.

So for now the approach we take with Harmony Core is to use CodeGen to generate a swagger data file, and then feed that file into the Swagger UI subsystem in order to produce documentation. This approach is producing usable results, but is an area that we intend to improve upon in the future as various third-party technologies mature.

Swagger is an extensive toolset, and we’re not going to get into great detail about what it is or how it works. We’re simply going to use one small part of Swagger that is known as Swagger UI. It’s a tool that can be used to interpret information that defines the endpoints and data structures of a Web API and is presented in a “swagger file”, and present the information in the form of a Web-based UI that allows developers to browse the details of the API, and interact with the actual service.

## Generating a Swagger File

To enable the generation of swagger API documentation in your Harmony Core development environment, edit your code generation batch file (`regen.bat`) and then locate and un-comment the `ENABLE_SWAGGER_DOCS` option.

Enabling this option causes one additional CodeGen command to be executed:

        codegen -s %DATA_STRUCTURES% -ms ^
                -t ODataSwaggerYaml ^
                -o %SolutionDir%%ServicesProject%\wwwroot ^
                   %STDOPTS%

And also causes additional code to be generated in the Startup class and SelfHost program.

Save your changes and then use it to regenerate your code.  If the generation of the swagger file was successful then one of the CodeGen messages should confirm the name of the file:

```
    - SwaggerFile.yaml
```

## Adding the Swagger File to your Project

Having created your swagger file for the first time, you should add it into your development environment, adding it to the `wwwroot` folder in the `Services` project.

## Ensuring Distribution with Your Application

Having added the file to the project, you should also select the file in Solution Explorer and then use the Properties window to set the value of `Copy to Output Directory` to `Copy always`. This will ensure that your API documentation is published to your web servers root content folder when you build or publish the application.

A swagger file is a file that describes the capabilities of a RESTful API and the data structures exposed by the API. Swagger files are usually presented in a format called YAML (YAML Ain’t Markup Language!), and can optionally use a JSON format also. We use the YAML format, because the YAML structure is very well suited for code generation.

## What's in a Swagger File

It's not important for you to be familiar with the content of a swagger file in order to take advantage of the documentation that can be generated from it, but if you are interested then go ahead and take a look in the file.

> **IMPORTANT:** Swagger files contain [YAML](http://yaml.org/) data, the heirarchy of which is HIGHLY dependent on indentation. Be VERY CAREFUL not to change ANYTHING in the file!

You will see that the file contains a hierarchical definition of our entire API and data models.

The content of this file will constantly change each and every time we generate code with different options in our regen script.

## Exploring the API Documentation

In addition to the generation of the swagger file, enabling the `ENABLE_SWAGGER_DOCS` option also caused additional code to be inserted into the Startup class of your environment.

As a result of these changes your self hosting program should now be configured to serve up the swagger documentation when requested in a browser, and you should be able to start your service and view the documentation, and use it ti interact with your REST API:

In Visual Studio, press `F5` to start the self-hosting environment.

When the application starts you should see additional information announcing that API documentation is available and providing the documentation URL.

Open a browser and go to https://localhost:8086/api-docs 

Take a few minutes to browse the API documentation and familiarize yourself with how it presents its self and works. In particular try the `Try it out` functionality which lets you interact with the actual running service in real time.

At the top of the documentation page you will find a link to the underlying swagger file (the YAML document). Like with the OData metadata, tooling is available that knows how to consume the raw swagger data and do things like generate client-side libraries to interact with your REST API.
