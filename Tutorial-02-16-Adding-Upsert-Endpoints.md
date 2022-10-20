![Harmony Core Logo](images/logo.png)

# Adding Upsert Endpoints

The term `Upsert` is used to describe an operation where an entity is `UPdated` if it already exists, but is `inSERTed` if it does not already exist.

[![VIDEO: Creating a Basic Solution](https://img.youtube.com/vi/YVKzxxkHXQw/0.jpg)](https://youtu.be/YVKzxxkHXQw)

In Harmony Core, as in many other RESTful web service implementations, an `HTTP PUT` operation is used to perform an upsert operation for an entity.

When performing an HTTP PUT there are several requirements that the client must comply with in order for an entity to be upserted. The client must:

* Include in the body of the HTTP request the data representing the entity, in JSON format, including valid data for primary properties, and any required fields.

* Include an HTTP request header named `Content-Type` that identifies the type of data being sent in the request body as being of type `application/json`.

* Include an HTTP request header named `Content-Length` that specifies the length of the data (in bytes) being sent in the request body. Note that some client tools, including Postman, will add this header automatically based on the data you pass.

If you need to create a new entity but have the primary key value for the new entity generated on the server, use a [create operation](Tutorial-02-15-Adding-Create-Endpoints) instead.

## Enabling Upsert Endpoints

To generate endpoints that allow clients to upsert entities via `HTTP PUT` operations, you must enable the `ENABLE_PUT` option:

1. Edit `regen.bat` and remove the rem comment from the beginning of the line, like this:

   ```
   set ENABLE_PUT=-define ENABLE_PUT
   ```

## Generating the Code

2. Save your changes to `regen.bat`.

3. If you don't already have a command prompt open in the solution folder, use the `Tools > Command Prompt (x64)` menu option to open a Windows command prompt, and type the following command:

   ```
   cd ..
   ```

4. Type the following command to regenerate your code:

   ```
   regen
   ```

As the batch file executes, you will see various messages confirming which source files are being generated.

5. Look for the word `DONE` to indicate that all code generation tasks completed successfully.

## What Changed

Enabling the `ENABLE_PUT` option causes an additional endpoint method to be added to each of the generated OData Controller classes. The new method (with most of the code removed from the procedure division) looks something like this:

```
{HttpPut("Customers(CustomerNumber={aCustomerNumber})")}
{Produces("application/json")}
{ProducesResponseType(StatusCodes.Status201Created)}
{ProducesResponseType(StatusCodes.Status400BadRequest)}
{ProducesResponseType(StatusCodes.Status404NotFound)}
;;; <summary>
;;; Create (with a client-supplied primary key) or replace a customer.
;;; </summary>
;;; <param name="aCustomerNumber">Customer number</param>
;;; <returns>Returns an IActionResult indicating the status of the operation and containing any data that was returned.</returns>
public method PutCustomer, @IActionResult
    {FromODataUri}
    required in aCustomerNumber, int
    {FromBody}
    required in aCustomer, @Customer
 proc

     ;; Validate inbound data
     if (!ModelState.IsValid)
        mreturn ValidationHelper.ReturnValidationError(ModelState)

     ;;Ensure that the key values in the URI win over any data that may be in the model object
     aCustomer.CustomerNumber = aCustomerNumber


endmethod
```

The sample code above was taken from `CustomersController.dbl` and, as you can see, the code accepts two parameters:

* A parameter named aCustomerNumber which is the primary key value for the entity to be upserted.
  * Notice that the parameter is decorated with an attribute `{FromODataUri}`, indicating that the data must be provided via a URL prarmeter of the HTTP request.

* A parameter named `aCustomer` which is a customer object containing the data for the customer to be created.
  * Notice that the parameter is decorated with an attribute `{FromBody}`, indicating that the data must be provided via the body of the HTTP request.

The little bit of code left at the top of the procedure division does two things:

* It checks the value of `ModelState.IsValid`, and if false returns an error.
  * Code that has already executed in the ASP.NET Core pipeline has already inspected the inbound data from the client, and if that data is determined to be invalid for any reason then ModelState.IsValid is set to false. By returning `ValidationHelper.ReturnValidationError(ModelState)` we ensure that the client will recieve an `HTTP 400 (bad request)` response, and also that information about the invalid data will be included in the body of the response to the client.

* It assigns the value of `aCustomerNumber` from the URL to the equivalent property in the `aCustomer` data object.
  * This ensures that if the client passes different customer numbers in the URL and request body, the value in the URL is used.

You will find similar new code in all of your other controllers.

If you are generating [Postman Tests](Tutorial-02-12-Postman-Tests) then a new PUT request is added to the folder for each entity type, but you will need to re-import the newly generated tests into Postman. The instructions will walk you through doing this later.

## Building the Code

6. Select `Build > Rebuild Solution` from the Visual Studio menu.

7. Check the `Output` window, you should see something like this:

   ```
   1>------ Rebuild All started: Project: Repository, Configuration: Debug Any CPU ------
   2>------ Rebuild All started: Project: Services.Models, Configuration: Debug Any CPU ------
   3>------ Rebuild All started: Project: Services.Controllers, Configuration: Debug Any CPU ------
   4>------ Rebuild All started: Project: Services.Isolated, Configuration: Debug Any CPU ------
   5>------ Rebuild All started: Project: Services, Configuration: Debug Any CPU ------
   6>------ Rebuild All started: Project: Services.Host, Configuration: Debug Any CPU ------
   ========== Rebuild All: 6 succeeded, 0 failed, 0 skipped ==========
   ```

## Testing the New Functionality

8. In Visual Studio, press `F5` (start debugging) to start the self-hosting application. Once again you should see the console window appear, with the messages confirming that your service is running.

It is not possible to test the functionality of the new endpoints using a web browser, because the functionality to be tested involves issuing an HTTP PUT request. Browsers can issue PUT requests, but only via the use of an HTML form or some client-side JavaScript code. So you will need to use some other tool, and our tool of choice is Postman.

9. Start `Postman` and close any request tabs that may be open.

10. Select `File > Import` from the Postman menu.

11. In the `IMPORT` dialog, click the `CHoose Files` button.

12. Browse to your main solution folder, select the `PostMan_ODataTests.postman_collection.json` file, then click the `Open` button.

13. Back in the `IMPORT` dialog, click the `Import` button.

14. In the `COLLECTION EXISTS` dialog, click the `Replace` button.

Postman will now re-load the tests in the `Harmony Core Sample API` collection, and you will notice that the total number of tests increases.

15. Open the `Customer Tests` folder and select the `PUT Create or update customer` request.

You will notice that:

* The HTTP method is set to `PUT`.
* The URL is set to `{{ServerBaseUri}}/{{ODataPath}}/v{{ApiVersion}}/Customers(CustomerNumber=123)`
* Click on the `Headers` tab and you will see that the `Content-Type` header is set to `application/json`
* Click on the `Body` tab and you will see that the request contains JSON data for a sample customer.

The JSON data does include a `CustomerNumber` property, and the value disagrees with the value in the URL, but as mentioned earlier the value in the URL will be used. Correct the value of the CustomerNumber property in the request body if you wish.

16. Click the big blue `Send` button.

Postman will again execute the request, wait for a response, parse the response, and display the details of the response in the UI. You should see that the response body looks something like this:

![Post Response Body](images/PostmanPutCreatedResponseBody.png)

Notice that the primary key in the entities' body was set to the value passed in the request URL. Also notice that the HTTP response was `201 (Created)`, indicating that on this occasion the `PUT` operation resulted in a new entity being created.

17. In the response tab-set, click on the `Headers` tab. You should see something like this:

![Post Response Headers](images/PostmanPutCreatedResponseHeaders.png)

As with a `POST` operation, you will notice that the service returned header named `Location`, the value of which is the URL that can be used to retrieve the newly-created entity. This behavior is defined as part of the REST pattern, but only when new entities are created. If the `PUT` operation had resulted in an entity UPDATE, then the `Location` header would not have been included in the response.

18. Click the big blue `Send` button again.

This time the response should look a little different:

![Post Response Headers](images/PostmanPutUpdatedResponseBody.png)

You just re-executed the `PUT` operation for the same customer, so this time the operation resulted in an existing entity (the one you just created) being `UPDATED`. Notice that the HTTP response this time is a `204 (No content)`. This response indicates a successful update to an existing entity. It is not necessary to return the data for the updated entity to the client, because the client just provided it to the server in the request!

19. Click on the `GET Read Customer` request and change the parameter value in the URL to a value of `123` before clicking the big blue `Send` button.

You should see that the GET endpoint was able to retrieve the entity that you just created and updated.

## Stop the Service

20. When you are done with your testing, stop the self-hosting application.

## Suppressing Upsert Endpoints

Enabling upsert endpoints adds endpoints to all of your code generated OData Controllers, but it is possible to prevent the generation of these endpoints for certain structures. This capability is documented in [structure specific endpoint control](Repository-Setup#structure-specific-endpoint-control).


***
> Next topic: [Adding Patch Endpoints](Tutorial-02-17-Adding-Patch-Endpoints)
***
