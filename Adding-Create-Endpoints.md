![Harmony Core Logo](images/logo.png)

# Adding Create Endpoints

Create operations are invoked when a client sends an HTTP POST request to the main collection endpoint of an entity, and cause a new entity to be created. The primary key value for the new entity will be automatically assigned by custom code that you must provide.

When performing an HTTP POST there are several requirements that the client must comply with in order for a new entity to be created:

* Include the data representing the new entity, excluding primary key information, but including at least valid data any other required fields, must be provided in JSON format in the body of the HTTP request.
* Include an HTTP request header named **Content-Type** that identifies the type of data being sent in the request body as being of type **application/json**.
* Include an HTTP request header named **Content-Length** that specifies the length of the data (in bytes) being sent in the request body. Note that some client tools may add this header automatically.

If you need to create a new entity but have the primary key value for the new entity provided by the client, use an [Upsert operation](Adding-Upsert-Endpoints) instead.

## Enabling Create Endpoints

***
**IMPORTANT**: Before enabling create endpoints you MUST have completed the [Adding a Primary Key Factory Class](Primary-Key-Factory-Class) step.
***

To generate endpoints that allow clients to create new entities via POST operations the `ENABLE_POST`option must be enabled in the regen batch file:

```
set ENABLE_POST=-define ENABLE_POST
```

## Generating the Code

Make sure that you have saved your changes to the regen batch file then execute the file. Remember to look for the word DONE to indicate that all code generation tasks completed successfully.

## What Changed

Enabling this option simply causes an additional endpoint method to be added to each of the generated OData Controller classes. The new method, with most of the code removed from the procedure division, looks like this:

```
{ODataRoute}
{Produces("application/json")}
{ProducesResponseType(^typeof(Customer),StatusCodes.Status200OK)}
{ProducesResponseType(StatusCodes.Status400BadRequest)}
{HttpPost}
;;; <summary>
;;; Create a new customer (automatically assigned primary key).
;;; </summary>
;;; <returns>Returns an IActionResult indicating the status of the operation and containing any data that was returned.</returns>
public method PostCustomer, @IActionResult
    {FromBody}
    required in aCustomer, @Customer
proc
    ;;Remove the primary key fields from ModelState
    ModelState.Remove("CustomerNumber")


endmethod
```

As you can see the code accepts a single customer object containing the data for the new customer that is to be created. Notice that the aCustomer parameter is decorated with an attribute `{FromBody}`. This indicates that it is expected that the data for the new customer is expected to be passed in the body of the HTTP request (in JSON format).

The one line of code that we left in the procedure division is, in this sample code `ModelState.Remove("CustomerNumber")`. This code ensures that any primary key (CustomerNumber is the primary key field in this case) that is provided by the client is removed before being passed along to the back-end code. Remember that with POST operations the primary key will be provided by the custom [primary key factory class](Primary-Key-Factory-Class).

You will find similar new code in all of your other controllers.

## Building the Project

Rebuild the Visual Studio solution and check the Output window to ensure that there were no errors.

## Testing the New Functionality

1. In Visual Studio, press F5 (start debugging) to start the self-hosting application. Once again you should see the console window appear, with the messages confirming that your service is running.

It is not possible to test the functionality of the new endpoints using a web browser, because the functionality to be tested involves issuing an HTTP POST request. Browsers can issue POST requests, but only via the use of an HTML form or some client-side JavaScript code. So you will need to use some other tool, and our tool of choice is Postman.

As we explained earlier, you can [generate postman tests](Postman-Tests) for all of the generated OData endpoints that your services exposes, but to teach you a little more about Postman, we'll configure things from scratch on this occasion.

2. Start Postman.

3. Make sure you have disabled **SSL Certificate Verification**. This is necessary because you are currently using a "self-signed" SSL certificate that PostMan will not by default trust. To check this, go to `File > Settings` and look on the `General` tab. Check that the switch control next to `SSL Certificate Verification` is set of the `OFF` position.

4. A Postman collection is simply a way of grouping tests together, think of it as a folder. If you already have a collection that you want to use, that's OK. If not, create a new one:
    * In the top left corner, click the `New` button/drop-down and select `Collection`.
    * Enter a name for the collection, maybe `My Custom Tests` then click the `Create` button.
    * The new collection should appear on the left side of the UI.

5. Right-click on the collection and select `Add Request` to display a dialog to create a new request.

6. Set the `Request name` to `Create a Customer` and press the `Save to <CollectionName>` button.

7. Below the collection, click on the new test, it will currently say `GET  Create a Customer`. You should see a new tab open in the main body of the utility that looks something like this:

![New Postman Request](images/PostManNewRequest.png)

8. The first thing you need to do is change the request from a `GET` request to a `POST` request. Do this via the drop-down immediately below where it says `Create a Customer`.

9. To the right, where it says `Enter request URL`, enter the URL of the new POST operation to create a customer, like this:

```
https://localhost:8086/odata/v1/Customers
```

Next you need to add a `Content-Type` header to tell the service that you are sending `JSON` formatted data in the body of the request.

10. Immediateley below where you entered the URL, click on the `Headers` tab, then click in the `Key` field and enter `Content-Type` (you should get IntelliSense style assistance), then click in the `Value` field in the same row and enter the MIME type `application/json` (again, you should get IntelliSense style assistance).

Your window should now look something like this:

![New Postman Request](images/PostManPartialRequest.png)

The final thing you need to do is to provide the data for the new customer record that you want to create.

11. Copy this JSON data to your clipboard:

```
{
  "Name": "Abe's Supplies",
  "Street": "Aberdeen Avenue",
  "City": "Chicago",
  "State": "IL",
  "ZipCode": 60604,
  "Contact": "Abe Smithson",
  "Phone": "(555) 111-2222",
  "Fax": "(555) 2222-3333",
  "FavoriteItem": 29,
  "PaymentTermsCode": "30",
  "TaxId": 987654321,
  "CreditLimit": 1000
}
```

12. Back in Postman, click on the `Body` tab, just to the right of the `Headers` tab, click on the `Body` tab, then select the `raw` radio button that appears just below, and `paste` the JSON customer data into the text control below the radio buttons.

Your window should now look something like this:

![New Postman Request](images/PostManCompleteRequest.png)

13. That's it, you're ready to issue the request. In the top-right corner of the UI, click the `Save` button, then click the `Send` button to issue the POST request.

You should see a response that looks like this:



***
> Next topic: [Adding Upsert Endpoints](Adding-Upsert-Endpoints)
***
