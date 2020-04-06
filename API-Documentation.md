![Harmony Core Logo](images/logo.png)

**IMPORTANT:** The documentation produced by the feature discussed here is Swagger UI documentation in the form of static YAML files that were code generated using a CodeGen template. This form of documentation does contain basic and accurate information but does have limitations when compared to other available sources of documentation.

If you chose to enable [API Versioning](API-Versioning) for your web service (which we strongly recommend for ALL services) then your service will also get Swagger UI documentation of a different type. In this scenario, the documentation is automatically generated at runtime, based on your exposed services, and is much more complete than manually generated documentation.

Note that the `API Documentation` and `API Versioning` features are mutually exclusive, only one of these features should be enabled, and we strongly recommend that you use [API Versioning](API-Versioning)

# Generating API Documentation

Every good web API includes documentation to assist developers in understanding how to interact with the service, and in many cases the documentation is interactive, allowing developers to actually exercise the service in real-time to experience how it service works.

A set of open source tools named [Swagger](https://swagger.io/) has emerged as a popular way of designing, modeling, building and documenting REST APIs.

So, for now, the approach we take with Harmony Core is to use CodeGen to generate a swagger data file and then feed that file into the Swagger UI subsystem in order to produce documentation. This approach is producing usable results but is an area that we intend to improve upon in the future as various third-party technologies mature.

Swagger is an extensive toolset, and we’re not going to get into great detail about what it is or how it works. We’re simply going to use one small part of Swagger that is known as Swagger UI. It’s a tool that can be used to interpret information that defines the endpoints and data structures of a Web API and is presented in a “swagger file”, and present the information in the form of a Web-based UI that allows developers to browse the details of the API, and interact with the actual service.

## Enabling API Documentation

To enable the generation of swagger API documentation in your Harmony Core development environment, edit your code generation batch file (`regen.bat`) and activate the ENABLE_SWAGGER_DOCS option by removing the `rem` statement from the beginning of the line, like this:

```
set ENABLE_SWAGGER_DOCS=-define ENABLE_SWAGGER_DOCS
```

**Note:** Do not enable this option at the same time as the 'ENABLE_API_VERSIONING' feature. These two features are mutually exclusive.

## What Changes

Enabling this option causes two additional CodeGen commands to be executed when you generate your code. In turn, these commands cause the following additional files to be generated:

```
Services\wwwroot\SwaggerFile.yaml
Services\wwwroot\<StructureNoplural>Types.yaml (one per repository structure)
```

In addition, enabling this option also causes changes WITHIN some existing source files:

1. Code is added to `Services.Host\SelfHost.dbl` to make the program display the URL to of the documentation in the self-hosting applications console window.

2. Various code changes are made in `Services\Startup.dbl` to enable the Swagger UI environment.

## Generate the Code

Save your changes to the batch file and regenerate your code.  You should see the output from the two new CodeGen commands included in the output messages:

```
codegen -s CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -ms -a CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -fo CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -t ODataSwaggerYaml -i D:\MyApi\Templates -o D:\MyApi\Services\wwwroot -e -lf -u D:\MyApi\UserDefinedTokens.tkn -define ENABLE_GET_ALL -define ENABLE_GET_ONE -define ENABLE_CREATE_TEST_FILES -define ENABLE_SWAGGER_DOCS -rps D:\MyApi\Repository\bin\Debug\rpsmain.ism D:\MyApi\Repository\bin\Debug\rpstext.ism -r

Task complete, 1 file generated.

 - SwaggerFile.yaml

codegen -s CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -a CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -fo CUSTOMERS ITEMS ORDERS ORDER_ITEMS VENDORS -t ODataSwaggerType -i D:\MyApi\Templates -o D:\MyApi\Services\wwwroot -e -lf -u D:\MyApi\UserDefinedTokens.tkn -define ENABLE_GET_ALL -define ENABLE_GET_ONE -define ENABLE_CREATE_TEST_FILES -define ENABLE_SWAGGER_DOCS -rps D:\MyApi\Repository\bin\Debug\rpsmain.ism D:\MyApi\Repository\bin\Debug\rpstext.ism -r

Task complete, 5 files generated.

 - CustomerTypes.yaml
 - ItemTypes.yaml
 - OrderTypes.yaml
 - OrderItemTypes.yaml
 - VendorTypes.yaml

```

## Add the New Files to your Project

Having created your swagger files for the first time, you need to add them to your development environment, by adding them to the `wwwroot` folder in the `Services` project. To do so:

1. In Solution Explorer, in the Services project, right-click on the `wwwroot` folder and select `Add > Existing Item`.
2. Browse into the Services\wwwroot folder.
3. Change the file types dropdown from `Synergy Files` to `All Files`.
4. In the `File name` box type *.yaml and press `enter`.
5. Select all of the YAML files and click the `Add` button.

## Distributing the Documentation

To ensure that the documentation files are deployed to production systems, it is necessary to mark them to be distributed as content files. To do this:

1. Select all of the YAML files.
2. Press F4 to display the Properties window.
3. Change the value of `Copy to Output Directory` from `Do not copy` to `Copy always`.
4. Close the Properties window.

This will ensure that your API documentation is published to your web servers root content folder when you build or publish the application.

## Viewing the API Documentation

Having added API documentation to your services, it should be available whenever the service is running. The self-hosting console app should display the URL of the API documentation, which is usually:

```
https://localhost:8086/api-docs
```

You should see something like this:

![API Documentation Home Page](images/TutorialApiDocumentation.png)

Take a few minutes to browse the API documentation and familiarize yourself with how it presents its self and works. In particular, try the `Try it out` functionality which lets you interact with the actual running service in real-time.

At the top of the documentation page, you will find a link to the underlying swagger file (the YAML document). Like with the OData metadata, tooling is available that knows how to consume the raw swagger data and do things like generate client-side libraries to interact with your REST API.

***
> Next topic: [Api Versioning](Api-Versioning)
***