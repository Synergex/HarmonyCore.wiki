![Harmony Core Logo](images/logo.png)

# API Documentation

The Microsoft library that we use to implement API versioning also has the ability to automatically produce Swagger API documentation for the web service, and this behavior is now enabled by default in all Harmony Core services.

You will notice that each time you start the self-hosting application, it displays the URL where the runtime-generated API documentation can be viewed. If you are working in a standard Harmony Core environment, this URL will be:

* https://localhost:8086/api-docs

## Viewing API Documentation

1. In Visual Studio, press F5 (start debugging) to start the self-hosting application.

You should see the console window appear, with the messages confirming that your service is running.

2. Open a web browser and navigate to the API documentation URL:

* https://localhost:8086/api-docs

You should see the API documentation home page, which at this point in the tutorial should look something like this:

![Harmony Core Logo](images/ApiDocsWithGetAll.png)

3. Take time to explore the documentation, which also allows you to interact with the running web services (try clicking `Try it Out` then `Execute`).

4. When you are finished, stop the service by terminating the self-hosting program.

***
> Next topic: [OData Query Support](OData-Query-Support)
***
