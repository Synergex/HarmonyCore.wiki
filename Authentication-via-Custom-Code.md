![Harmony Core Logo](images/logo.png)

# Authentication via Custom Code

This method of performing authentication can be used when you want to completely control the authentication process within the context of your Harmony Core service and is particularly appropriate if you already have user authentication information managed based on custom code as part of your overall application.

Even though custom code authentication does not use an OAuth 2.0 server to issue JSON Web Tokens, that is really the only difference. A JWT is still issued, by your custom code, and is still passed around between the client and server, and used in exactly the same way. A custom authentication system is no less secure than an OAuth 2.0 based solution (as long as you take appropriate steps to protect the user data in your back-end environment), and works well for many existing application infrastructures.

## Enabling Custom Authentication

To enable custom authentication the ENABLE_AUTHENTICATION and ENABLE_CUSTOM_AUTHENTICATION options must be enabled in the regen batch file:

```
set ENABLE_AUTHENTICATION=-define ENABLE_AUTHENTICATION
set ENABLE_CUSTOM_AUTHENTICATION=-define ENABLE_CUSTOM_AUTHENTICATION
```

## Generating the Code

Make sure you save changes to the batch file, then execute it to regenerate your code.

## What Changed

Adding the `ENABLE_AUTHENTICATION` and `ENABLE_CUSTOM_AUTHENTICATION` options causes the following changes in the generated code:

* A new source file named `AuthenticationModels` is generated into the root folder of the `Services.Models` project.
* Two new source files named `AuthenticationController` and `AuthenticationTools.dbl` are generated into the root folder of the `Services.Controllers` project.
* An additional namespace `Microsoft.AspNetCore.Authorization` is imported into all controller classes.
* All controller classes are decorated with an `{Authorize}` attribute.
  * If xfServerPlus Migration is enabled then similar changes are made in all `InterfaceController classes`.
* If [Postman tests](Postman-Tests) are being generated then additional operations which are examples of obtaining access tokens are added to the generated Postman tests file.
* Three additional namespaces `Microsoft.AspNetCore.Authorization`, `Microsoft.AspNetCore.Authentication.JwtBearer` and `Microsoft.IdentityModel.Tokens` are imported into the `Startup` class in the `Services` project.
* Additional code is generated into the `Startup.ConfigureServices` and `Startup.Configure` methods.

## Adding New Code to the Solution

1. Add the newly generated file `AuthenticationModels.dbl` to the `Services.Models` project.
3. Add the two newly generated files `AuthenticationController` and `AuthenticationTools.dbl` to the `Services.Controllers` project.

## Reviewing the New Code

### AuthenticationModels.dbl

### AuthenticationTools.dbl

### AuthenticationController.dbl

## Verifying that Authentication is Required

Rebuild the solution, start the self-hosting application, and attempt to access any endpoint of the service, either using a browser or Postman. For example, try to retrieve all customers:

```
https://localhost:8086/odata/v1/Customers
```

If you used a web browser you will most likely see a response that looks something like this:

![Harmony Core Logo](images/401_unauthorized_edge.png)

And in Postman you will see a response like this:

![Harmony Core Logo](images/401_unauthorized_postman.png)

As mentioned earlier, when you add the `ENABLE_AUTHENTICATION` option an `{Authorize}` attribute is added to all code-generated controller classes, requiring a valid JWT to be presented in order to access all endpoints exposed by the controller. And if you add custom controllers to your service you can similarly protect those operations simply by adding the `{Authorize}` attribute.

So in order to access your service you must first access the new Authorization/GetToken endpoint via a POST request, and include an AuthorizationRequest object (in JSON format) in the request body. As you saw earlier, the authentication code is currently hard-coded to look for a username of "username" and a password of "password". So your request body needs to look like this:

```
{
    "Username": "username",
    "Password": "password"
}
```

## Obtaining a Token


## Using the Token to Access the Service



