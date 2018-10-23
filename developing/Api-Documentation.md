![Harmony Core Logo](images/logo.png)

[<Previous Topic](Self-Hosting) | [Next Topic>](Postman-Tests)

# API Documentation

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

## Generating API Documentation

[Back to top](#devpartner-2018-workshop)

Every good web API includes documentation that assists developers to understand how to interact with the service, and in many cases allows developers to actually interact with the service in real time to experience how the service works.

In the world of RESTful web services a set of open source tools called Swagger (from SMARTBEAR) has emerged as a very popular way of modelling and documenting RESTful API’s.

For ASP.NET Web API there is a toolset called Swashbuckle that is able to parse the WebAPI controllers and automatically generate the swagger data necessary to generate a Swagger UI. Unfortunately that toolset doesn’t currently work well with OData services, although it appears that the developers are working on that.

So for now the approach we will take is to use CodeGen to generate the swagger data in a file, then feed that file into the Swagger UI subsystem to produce documentation.

Swagger is an extensive toolset, and we’re not going to get into great detail about what it is or how it works. We’re simply going to use one small part of Swagger that is known as Swagger UI. It’s a tool that can be used to interpret information that defines the endpoints and data structures of a Web API and is presented in a “swagger file”, and present the information in the form of a Web-based UI that allows developers to browse the details of the API, and interact with the actual service.

73.	Edit `regen.bat` and locate and un-comment the `ENABLE_SWAGGER_DOCS` option.

Enabling this option causes one additional CodeGen command to be executed:

        codegen -s %DATA_STRUCTURES% -ms ^
                -t ODataSwaggerYaml ^
                -o %SolutionDir%%ServicesProject%\wwwroot ^
                   %STDOPTS%

And also causes additional code to be generated in the Startup class and SelfHost program.

74.	Type `Ctrl + S` to save changes then select elect `Tools > Generate Code` from the menu.

75.	Check the `Output` window, the most recent messages should be like this:

            Task complete, 1 file generated.

            - SwaggerFile.yaml

76.	Add the new file to the `wwwroot` folder in the `Services` project.

77.	Select the `SwaggerFile.yaml` file and then press `F4` to display the file properties window.

78.	Set the value of `Copy to Output Directory` to `Copy always`

79.	Close the properties window.

A swagger file is a file that describes the capabilities of a RESTful API and the data structures exposed by the API. Swagger files are usually presented in a format called YAML (YAML Ain’t Markup Language!), and can optionally use a JSON format also. We use the YAML format, because the YAML structure is very well suited for code generation.

80.	Edit `SwaggerFile.yaml` but DO NOT CHANGE ANYTHING, NOT EVEN SPACES!

You will see that the file contains a hierarchical definition of our entire API and data models. Note that the content of this file will constantly change each and every time we generate code with different options in our regen script.

81.	Close the file.

**STEVE: USE TEAM EXPLORER CHANGES TO SHOW THE CHANGES IN THE STARTUP AND SELFHOST CODE**

The hosting environment that we have generated now configured to serve up the swagger documentation, and we should be able to view the Swagger API documentation for our RESTful Web API:

82.	Press `F5` to start the self-hosting environment.

When the self-host application starts you should see an additional information message announcing that API documentation is available and providing the documentation URL.

83.	When the server console application appears, go to your web browser and navigate to https://localhost:8086/api-docs 

84.	Take a few minutes to browse around in the API documentation and familiarize yourself with how it presents its self and works.

85.	In particular try the Try it out functionality which lets you interact with the actual running service in real time.

**STEVE: DEMONSTRATE OPERATIONS USING THE SWAGGER UI**

Notice that at the top of the page there is a link to the underlying swagger file (the YAML document). Like with the OData metadata, there are tools available that will consume the raw swagger data and again allow you to do things like generate client-side libraries to interact with the exposed services.

86.	Close the browser but leave the host application running.

---

[<Previous Topic](Self-Hosting) | [Next Topic>](Postman-Tests)

---