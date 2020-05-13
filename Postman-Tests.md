![Harmony Core Logo](images/logo.png)

# Generating Postman Tests

[Postman](https://www.getpostman.com) is an application that is frequently used by web service developers to test their APIs; it allows them to fully interact with their HTTP-based web services, using all of the required HTTP methods, and working with things like custom HTTP headers, without the need to write code.

In Harmony Core development environments, if you have chosen to generate OData endpoints, then you also have the option of generating Postman tests for those endpoints that allow you to test them using Postman. This provides you with a quick and easy way of validating whether your APIs are behaving as expected.

Within Postman developers work within a `Workspaces`, and those workspaces contain `Collections`. Each collection is like a root folder within the workspace and is typically used to collect together the various `Requests` for a particular application or API. Within collections, you can optionally use folders to further organize your 'Requests' within the collection. Each `Request` represents a single HTTP operation. For example a request may define an HTTP GET operation to a specific URL, perhaps the URL of your "get all customers" endpoint.

![Harmony Core Logo](images/PostmanOverview.png)


When you enable the generation of 

## Generating Postman Tests

To enable the generation of these additional endpoints, edit regen.bat then locate and remove the rem comment from the ENABLE_POSTMAN_TESTS option, like this:

```
set ENABLE_POSTMAN_TESTS=YES
```

## Generating the Code

Make sure to save your changes to the batch file, then execute it to regenerate your code.

## What Changed

Having enabled this new option you will find that one additional file is generated, directly in the main solution directory. The name of the file is:

```
PostManTests.postman_collection.json
```

The content of this new file uses a JSON dialect which conforms to the way that the Postman application exports the information about tests that a developer may have manually defined in the Postman UI. So you can use the import function within Postman to import all of the tests that were generated for your OData service endpoints.

## Importing the Generated Test File

Start Postman and use the Import function (File > Import, or click the Import button near the top left corner of the applications) to load the tests into the UI ready for use.

Having imported the test file you should see a new `Collection` named `Harmony Core Sample API`, and you should see the tests displayed below there, categorized by data entity type.

## Configuring Postman to Allow Self-Signed Certificates

The first time you start Postman you will need to allow communication with web sites that are using self-signed TLS certificates. You can do this by selecting From the Postman menu select `File > Settings` from the Postman menu. You should then see a `SETTINGS` dialog containing an option `SSL Certificate Verification`. Ensure that the switch control to the right of that option is turned `OFF`.

## Changing Sample Key Values

When we generate the Postman export file we insert sample values for the values of the various keys in some of the URLs, we use the value 123 for the value of numeric fields, and the value 'ABC' for the value of alpha fields. You will need to replace these values in the URL's of the various test operations before attempting to execute each test.

## Testing an Endpoint

If you are using the Harmony Core sample repository and data then you can use Postman to test an operation like this:

1. Build your solution, start the self-hoasting application.
2. Start Postman.
2. Under `Collections`, select the expand the `Harmony Core Sample API` collection, then expand `Customer Tests` folder.
3. Select the `GET Read Customer` test. This will open a new tab in the main body of the program, the title of the tab will be `GET Read Customer`.
4. Towards the top of the tab up will see the URL of the operation that will be tested, which will look something like this:
   ```
   {{ServerBaseUri}}/Customers(CustomerNumber=123)
   ```
   The `{{ServerBaseUri}}` part of the URL is a reference to a `Collection Variable`. If you edit the properties of the collection that you are working in you will see that it is set to the base URL of your test service (https://localhost:8086/odata/v1).
5. Notice that the value of the CustomerNumber parameter used in the URL is set to 123, but that customer does not exist in the sample database. So change the value to a number that does exist, between 1 and 38.
6. Click the `Send` button that you will see to the right of the URL.

The final step above executes the operation and you should see the resulting data displayed lower down in the UI. Also notice that slightly above and too the right of the result data you will see a display that shows the HTTP response code that was received from the service, as well as the elapsed time taken to execute the operation and the size of the data that was returned. For example:

```
Status: 200 OK   Time: 54ms    Size: 676B
```

This is only intended to be a very brief introduction to Postman, which is an extensive and powerful tool. We recommend that you learn all about the application and how to use it. Here is the [Postman Documentation](https://learning.postman.com/docs/postman/launching-postman/introduction).

***
> Next topic: [Supporting CRUD Operations](Supporting-CRUD-Operations)
***
