![Harmony Core Logo](images/logo.png)

# Generating and Using Postman Tests

[Postman](https://www.getpostman.com) is an application that is frequently used by web service developers to test their APIs. It allows them to fully interact with their HTTP-based web services, using all of the required HTTP methods and working with things like custom HTTP headers without the need to write code.

[![VIDEO: Creating a Basic Solution](https://img.youtube.com/vi/Ktm1dtti-wo/0.jpg)](https://youtu.be/Ktm1dtti-wo)

In Harmony Core development environments, if you have chosen to generate OData endpoints, you also have the option of generating Postman tests for those endpoints that allow you to test them using Postman. This provides you with a quick and easy way of validating whether your APIs are behaving as expected.

Within Postman, developers work within `Workspaces`, and those workspaces contain `Collections`. Each collection is like a root folder within the workspace and is typically used to collect the various `Requests` for a particular application or API. Within collections, you can optionally use folders to further organize your 'Requests' within the collection. Each `Request` represents a single HTTP operation. For example, a request may define an HTTP GET operation to a specific URL, perhaps the URL of your "get all customers" endpoint.

![Harmony Core Logo](images/PostmanOverview.png)

Developers can manually create workspaces, collections, folders, and tests, and can optionally export the information about those things to a JSON file that can be version controlled or shared with other developers.

When you enable the generation of Postman tests within a Harmony Core environment, we simply use CodeGen to generate a JSON file that has the same format as a Postman export file for a collection. The developer can then simply import this file into a Postman workspace to get access to all of the included requests.

## Generating Postman Tests

To enable the generation of a Postman tests export file, you must enable the `ENABLE_POSTMAN_TESTS` option:

1. Edit `regen.bat` and remove the rem comment from the beginning of the line, like this:

   ```
   set ENABLE_POSTMAN_TESTS=YES
   ```

## Generating the Code

2. Save your changes to `regen.bat`.

3. If you don't already have a command prompt open in the solution folder, use the `Tools > Command Prompt (x64)` menu option to open a Windows command prompt, and type the following command:

   ```
   cd ..
   ```

4. Enter the following command to regenerate your code:

   ```
   regen
   ```

As the batch file executes, you will see various messages confirming which source files are being generated.

5.  Look for the word `DONE` to indicate that all code generation tasks completed successfully.

## What Changed

Having enabled this new option, you will find that two additional files are generated in your main solution directory. The names of the files are:

```
PostMan_ODataTests.postman_collection.json
Postman_LocalDevelopment.postman_environment.json
```

## Importing the Generated Test and Environment Files

6. Start Postman.

7. Use the Import function (`File > Import`, or click the `Import` button near the top left corner of the application) to load the test and environment files.

Having imported the test file, you should see a new `Collection` named `Harmony Core Sample API (OData)`. The collection will contain a folder for each entity type, and within each folder, you will find the individual requests that can be used to test each of the OData endpoints of your service.

You should also see a new environment, `LocalDevelopment`, which defines a number of environment variables used by the tests in the new collection. 

## Selecting the Environment

The tests in the `Harmony Core Sample API (OData)` collection rely on environment variable settings in the `LocalDevelopment` environment you just imported, so this environment must be set as the active environment for Postman:

8. Use the environment selector at the top right of the Postman UI to select `LocalDevelopment`. (The first time you use Postman, this option will be set to `No Environment`.)

## Configuring Postman to Allow Self-Signed Certificates

The first time you start Postman, you will need to allow communication with web sites that are using self-signed TLS certificates. To do so,

9. Select `File > Settings` from the Postman menu.

10. In the 'General' tab of the `SETTINGS` dialog, look for a switch control labeled `SSL Certificate Verification` and ensure that that option is turned `OFF`.

11. Close the `SETTINGS` dialog.

## Testing an Endpoint

12. In Visual Studio, press `F5` (Start Debugging) to start the self-hosting application. Once again, you should see the console window appear, with the messages confirming that your service is running.

13. Back in Postman, under `Collections`, expand the `Harmony Core Sample API` collection, and then expand the `Customer Tests` folder.

14. Select the `GET Read Customers` request. 

This will open a new tab in the main body of the application. The title of the tab will be `GET Read Customers`, and it should look something like this:

![Postmand Read Customers request](images/PostmanReadCustomersRequest.png)

Just below the requests tab, you will see the HTTP method that will be used for the request (`GET` in this case), as well as the URL of the request that will be executed. The URL will look something like this:

   ```
   {{ServerBaseUri}}/{{ODataPath}}/v{{ApiVersion}}/Customers?$top=3
   ```

   The items in double curly brackets brackets reference environment variables defined in the `LocalDevelopment` environment. For example, the `{{ServerBaseUri}}` part of the URL is a reference to an environment variable defined in `LocalDevelopment`. If you examine the settings in `LocalDevelopment`, you will see that `{{ServerBaseUri}}` is set to the base URL of your test service (`https://localhost:8086`). Defining environment variables in an environment like this makes it easy to change the base URL of the service in one place, thus updating all the requests in the collection.

15. Click the big blue `Send` button that you will see to the right of the URL.

Clicking the `Send` button makes Postman issue the HTTP request to your service, wait for and receive whatever response comes back from the service, parse that response, and display the details in the UI. The response should look something like this:

![Harmony Core Logo](images/PostmanReadCustomersResponse.png)

You will notice that within the main tab that represents the entire request, there are two embedded tab-sets.

The first tab-set contains tabs for `Params`, `Authorization`, `Headers`, `Body`, `Pre-request Script`, `Tests`, and `Settings`. This represents the REQUEST to the service.

The second tab-set contains tabs for `Body`, `Cookies`, `Headers`, and `Test Results`. This represents the RESPONSE from the service, and you will see that the body of the response contains the JSON data for the top three customers.

To the right of the response tabs, you will see a small section that presents a summary of the status of the request. For example:

```
Status: 200 OK   Time: 17 ms    Size: 1.18 KB
```

## Requests Requiring URL Parameters

When we generate the Postman export file, we insert sample values for the values of the various keys in some of the URLs, we use the value 123 for the value of numeric fields, and we use the value 'ABC' for the value of alpha fields. You will need to replace these values in the URLs of the various test operations before attempting to execute each test.

16. Click on the request `Read Customer`.

You will notice that this request requires that a value be passed to a `CustomerNumber` parameter, but the arbitrary value 123 has been inserted when the Postman tests were generated:

   ```
   {{ServerBaseUri}}/{{ODataPath}}/v{{ApiVersion}}/Customers(CustomerNumber=123)
   ```

17. Click the big blue `Send` button.

You should find that the service will respond with an HTTP `404 (Not Found)` response. This is because there is no customer with that customer number.

18. Change the parameter value from `123` to a valid customer number (between `1` and `38`), then click the big blue `Send` button again.

This time you should once again see a `200 OK` response, and you should see the data for the customer that you requested.

## Stop the Service

19. When you are done with your testing, stop the self-hosting application.

## Learning Postman

This is only intended to be a very brief introduction to Postman, which is an extensive and powerful tool. We recommend that you learn all about the application and how to use it. Here is the [Postman Documentation](https://learning.postman.com/docs/postman/launching-postman/introduction).

***
> Next topic: [Supporting CRUD Operations](Tutorial-02-13-Supporting-CRUD-Operations)
***
