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

As you can see there are section headings for each of the main entity types, and below those headings are colored lines that represent the various endpoints that are available for that entity type.

Currently, you only see one operation for each entity, which is a GET operation to retrieve the entire collection of entities.

3. Click the blue `GET` button below the `Customers`

4. When you are finished, stop the service by terminating the self-hosting program.

***
> Next topic: [OData Query Support](OData-Query-Support)
***
