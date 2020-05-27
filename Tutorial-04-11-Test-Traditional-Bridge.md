![Harmony Core Logo](images/logo.png)

# Test Traditional Bridge

Finally, you have all the pieces in place and you should be able to now start up your service and test the new endpoints that are associated with your Traditional Bridge functions.

## Start the Service

1. In Visual Studio, press `F5` (start debugging) to start the self-hosting application. You should see the console window appear, with the messages confirming that your service is running.

## Start Postman and Obtain an Access Token

2. Start the Postman utility.

## Obtain an Access Token

3. If you do not have authentication enabled in your service, skip to the next section.

4. In Postman, use your "Authenticate and Get JWT" request to obtain a valid JSON Web Token.

5. Copy the JSON Web Token to the clipboard.

## Create new Postman Collection

6. In Postman, Create a new Collection named `Traditional Bridge Tests`.

7. Edit the properties of the collection and in the `COLLECTION PROPERTIES` dialog, go to the `Authorization` tab, set `TYPE` to `Bearer Token` and paste the JSON Web Token into the `Token` field.

8. Go to the `Variables` tab, create a new variable 'ServerBaseUrl' and set to `https://localhost:8086`.

9. Click the `Update` button to save and close the `EDIT COLLECTION` dialog.

## Test GetEnvironment

10. Right-click on the `Traditional Bridge Tests` collection, select `Add Request`, set `Request name` to `GetEnvironment`, and click the `Save to Traditional Bridge Tests` button.

11. In the collection, select the `GetEnvironment` request.

12. Set the URL to `{{ServerBaseUrl}}/TraditionalBridge/GetEnvironment`

13. Click the big blue `Send` button.

If all is well, you should see an `HTTP 200 OK` response and the response body should contain something like:

```
DBL/MS-WINDOWS Version 11.1.1c
```

## Test GetLogicalName

14. Right-click on the `Traditional Bridge Tests` collection, select `Add Request`, set `Request name` to `GetLogicalName`, and click the `Save to Traditional Bridge Tests` button.

15. In the collection, select the `GetLogicalName` request.

16. Set the URL to `{{ServerBaseUrl}}/TraditionalBridge/GetLogicalName/DBLDIR`

17. Click the big blue `Send` button.

If all is well, you should see an `HTTP 200 OK` response and the response body should contain something like:

```
C:\Program Files\Synergex\SynergyDE\dbl
```

## Test AddTwoNumbers

18. Right-click on the `Traditional Bridge Tests` collection, select `Add Request`, set `Request name` to `AddTwoNumbers`, and click the `Save to Traditional Bridge Tests` button.

19. In the collection, select the `AddTwoNumbers` request.

20. Set the URL to `{{ServerBaseUrl}}/TraditionalBridge/AddTwoNumbers/1.1/2.2`

21. Click the big blue `Send` button.

If all is well, you should see an `HTTP 200 OK` response and the response body should contain something like:

```
3.3
```

That's it, you have successfully implemented a Harmony Core Traditional Bridge environment.

