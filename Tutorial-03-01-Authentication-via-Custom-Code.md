![Harmony Core Logo](images/logo.png)

# Tutorial 3: Authentication via Custom Code

Custom authentication is useful when you need to completely control the user authentication process within the context of your Harmony Core service. It is particularly appropriate if you already have user authentication information managed by custom code in your application.

Even though custom code authentication does not use an OAuth 2.0 server to issue JSON Web Tokens, that is the only difference. JSON Web Tokens are issued by code that you write, are still passed around between the client and server, and are used in the same way. Using custom authentication is no less secure than an OAuth 2.0 based solution (as long as you take appropriate steps to protect the user data in your back-end environment) and works well for many existing application infrastructures.

> **IMPORTANT:** Before starting this tutorial, you must have created a complete and working Harmony Core service by completing either the [Creating a Demo Service](Tutorial-01-01-Building-a-Demo-Service) or [Building a Service From Scratch](Tutorial-02-01-Building-a-Service-From-Scratch) tutorial.

## Enabling Custom Authentication

To enable custom authentication, you must enable the `ENABLE_AUTHENTICATION` and `ENABLE_CUSTOM_AUTHENTICATION` options: 

1. Edit `regen.bat` and remove the rem comment from the beginning of the lines for these options, like this:

   ```
   set ENABLE_AUTHENTICATION=-define ENABLE_AUTHENTICATION
   set ENABLE_CUSTOM_AUTHENTICATION=-define ENABLE_CUSTOM_AUTHENTICATION
   ```

## Generating the Code

2 Save your changes to `regen.bat`.

3. If you don't already have a command prompt open in the solution folder, use the `Tools > Command Prompt (x64)` menu option to open a Windows command prompt, and type the following command:

   ```
   cd ..
   ```

4. Type the following command to regenerate your code:

   ```
   regen
   ```

As the batch file executes, you will see various messages confirming which source files are being generated.

5. Look for the word DONE to indicate that all code generation tasks completed successfully.

## What Changed

Adding the `ENABLE_AUTHENTICATION` and `ENABLE_CUSTOM_AUTHENTICATION` options causes the following changes in the generated code:

* A new source file named `AuthenticationModels.dbl` is generated into the root folder of the `Services.Models` project.

* Two new source files, named `AuthenticationController.dbl` and `AuthenticationTools.dbl`, are generated into the root folder of the `Services.Controllers` project.

* An additional namespace, `Microsoft.AspNetCore.Authorization`, is imported into all controller classes.

* All controller classes are decorated with an `{Authorize}` attribute, meaning that the operations in the class can only be accessed by authenticated users.

* If xfServerPlus Migration is enabled, similar changes are made in all `InterfaceController classes`.

* If [Postman tests](Tutorial-02-12-Postman-Tests) are being generated, additional operations are added to the Postman tests file, providing examples of obtaining tokens.

* Three additional namespaces `Microsoft.AspNetCore.Authorization`, `Microsoft.AspNetCore.Authentication.JwtBearer` and `Microsoft.IdentityModel.Tokens` are imported into the `Startup` class in the `Services` project.

* Additional code is generated into the `ConfigureServices` and `Configure` methods in the `Services` class.

## Adding New Code to the Solution

As previously mentioned, activating custom authentication causes three new files to be generated into two of your existing project directories. You need to add those files to your Visual Studio projects.

6. Add the newly generated file `AuthenticationModels.dbl` to the `Services.Models` project.

7. Add the two newly generated files `AuthenticationController` and `AuthenticationTools.dbl` to the `Services.Controllers` project.

Note that unlike with other areas in Harmony Core code generation, these three source files provide a basic working example of how to incorporate custom authentication in your environment, but it is likely that you will need to alter the code to meet your exact requirements. For that reason, the regen batch file generates these files only if they do not exist. If the files exist, they will not be overwritten when re-generating the code.

## Reviewing the New Code

Before proceeding with the tutorial, it is a good idea to review the three new source files.

### AuthenticationModels.dbl

This source file is a simple model class that defines properties named `Username` and `Password`. The model defines the data that clients must provide to the authentication endpoint to prove the identity of the represented user.

```
namespace Services.Models

    public class GetTokenRequest

        public readwrite property Username, string

        public readwrite property Password, string

    endclass

endnamespace
```

If your application uses simple username/pasword authentication, this model provides exactly what you need.

The properties of this class determine the shape of the JSON data that clients must pass in the body of the POST request to the `GetToken` endpoint. So to pass a username and password, a client might pass JSON like this:

```
{
    "Username": "username",
    "Password": "password"
}
```

Other applications may require additional information from the client to process a login, in which case you will need to alter the properties of the model class as necessary. For example, your application may require that a numeric "Warehouse ID" be provided, in which case you would add an additional property to the model class.

Don't worry about the fact that this JSON data is in plain text. All communication with a Harmony Core service is encrypted because Harmony  Core enforces the use of HTTPS.

### AuthenticationTools.dbl

This code is somewhat complicated, but what it does is quite simple. It exposes a public method named `GetToken` that, by default, accepts a username and a timeout value. The method then constructs and returns a JSON Web Token containing the username as a claim named "token" with an expiration date based on the timeout value provided.

```
namespace Services.Controllers

    public static class AuthenticationTools

        public static method GetIssuer, string
        proc
            ;Set the name of the "issuer" of the JWT. This is frequently the name of an organization.
            mreturn "<CUSTOM_JWT_ISSUER>"
        endmethod

        public static method GetAudience, string
        proc
            ;Set the name of the "audience" of the JWT. This is frequently the name of an API or service.
            mreturn "<CUSTOM_JWT_AUDIENCE>"
        endmethod

        public static method GetKey, [#]Byte
        proc
            ;TODO: Obtain the private encryption key. PLEASE don't do it this way in production environments.
            mreturn Encoding.UTF8.Getbytes("This is the secret value or password that is used as the encryption key. In production environments you should use something far more complex and random, and should not embed the value in source code like this. We recommend using some secure key storage mechanism such as Azure KeyVault. E995CAFA-A47E-4D39-8142-5AA201A7E19E")
        endmethod

        private static ourKey, @SymmetricSecurityKey, new SymmetricSecurityKey(GetKey())

        public static method GetToken  ,string
            aUser,          string
            aTokenDuration, int
            ;;Cound add other parameters to pass in custom claims to be added to the JWT.

            record
                logical,    a40
                loglen,     i4
                tokdur,     d8

        proc

            ;;Token duration in hours
            data tokenDuration, int ,0

            if (aTokenDuration > 0) then
                tokenDuration = aTokenDuration
            else
            begin
                xcall getlog('HARMONY_TOKEN_DURATION',logical,loglen)
                if (loglen) then
                begin
                    tokdur = ^d(logical(1:loglen))
                    tokenDuration = tokdur
                    if (tokenDuration > 8767)
                        tokenDuration = 8767 ;max is 1 year
                end
                else
                    tokenDuration = 0
                if(tokenDuration < 1)
                begin
                    using aTokenDuration select
                    (-2),
                        tokenDuration = 12 ;;Login()
                    (),
                        tokenDuration = 1 ;;LoginAs()
                    endusing
                end
            end

            ;;  Create Security key  using private key above:
            ;;  not that latest version of JWT using Microsoft namespace instead of System
            ;;  Also note that ourKey length should be >256b
            ;;  so you have to make sure that your private key has a proper length

            data credentials, @Microsoft.IdentityModel.Tokens.SigningCredentials, new SigningCredentials(ourKey, SecurityAlgorithms.HmacSha256Signature, SecurityAlgorithms.Sha256Digest)
            data handler = new JwtSecurityTokenHandler()
            data ident = new ClaimsIdentity()

            ident.AddClaim(new Claim("token", %atrimtostring(aUser)))

            ;Add custom claims as necessary
            ;ident.AddClaim(new Claim("name1", "value1"))
            ;ident.AddClaim(new Claim("name2", "value2"))
            ;ident.AddClaim(new Claim("name3", "value3"))

            data theFuture, DateTime, DateTime.Now.AddHours(tokenDuration)
            data current,   DateTime, DateTime.Now.AddHours(-1)

            data betterToken = handler.CreateJwtSecurityToken(AuthenticationTools.GetIssuer(), AuthenticationTools.GetAudience(), ident, new Nullable<DateTime>(current),new Nullable<DateTime>(theFuture), new Nullable<DateTime>(DateTime.Now), credentials, ^null)

            ;;  Token to String so you can use it in your client
            data tokenString = handler.WriteToken(betterToken)

            ;data validatedToken, @SecurityToken
            ;handler.ValidateToken(tokenString, new TokenValidationParameters() { IssuerSigningKey = securityKey }, validatedToken)

            mreturn tokenString

        endmethod

    endclass

endnamespace
```

In the code, you will see comments that tell you that whether you need to build additional "claims" into the JWT that is produced. You can modify the `GetToken` method by adding additional parameters and then add more `ident.AddClaim` calls to store the information passed via those new parameters in the JSON Web Token that is constructed.

### AuthenticationController.dbl

This file defines a web service controller that is accessible at the URL `/Authentication`, and the controller exposes an endpoint named `GetToken` that is accessible via an `HTTP POST` operation:

```
namespace Services.Controllers

    {Route("Authentication")}
    public class AuthenticationController extends ControllerBase

        {AllowAnonymous}
        {Route("GetToken")}
        ;;; <summary>
        ;;; 
        ;;; </summary>
        ;;; <returns></returns>
        public async method Post_GetToken, @Task<ActionResult>
            {FromBody}
            required in aRequest, @GetTokenRequest
        proc
            if (!ModelState.IsValid)
            begin
                mreturn BadRequest()
            end

            ;TODO: Authenticate the user login. For now we'll hard code some valid credentials
            if (aRequest.Username.ToUpper().Equals("USERNAME") && aRequest.Password.Equals("password")) then
            begin
                data tokenValidHours, int, 24
                ;;To add custom claims to the JWT, add parameters to GetToken and pass values here!
                data accessToken, string, AuthenticationTools.GetToken(aRequest.username,tokenValidHours)
                mreturn ok(accessToken)
            end
            else
            begin
                mreturn Unauthorized()
            end
        endmethod

    endclass

endnamespace
```

Notice that the method is decorated with an `{AllowAnanymous}` attribute. That's important, as it ensures that a valid token is NOT required in order to access the endpoint that is used to obtain a token!

Notice also that the method accepts a single parameter:

```
{FromBody}
required in aRequest, @GetTokenRequest
```

This means that clients must pass data that represents a `GetTokenRequest` object via the body of the HTTP request. Of course, as was discussed earlier, that data is passed in JSON format.

The code in the method includes some hard-coded logic to verify that the username is "USERNAME" (not case sensitive) and the password is "password" (case sensitive), and if so, it calls the `AuthenticationTools.GetToken` method that you just looked at to obtain a JWT containing the authenticated user's username. The JWT is then returned to the client via the return value of the method.

## Verifying that Authentication is Required

8. Rebuild the solution and start the self-hosting application.

9. Attempt to access any code-generated OData endpoint of your service, either using a browser or Postman. For example, if your service is based on the Harmony Core sample data, try to retrieve all customers:

   ```
   https://localhost:8086/odata/v1/Customers
   ```

If you used a web browser, you will most likely see a response that looks something like this:

![Harmony Core Logo](images/401_unauthorized_edge.png)

And in Postman you will see a response like this:

![Harmony Core Logo](images/401_unauthorized_postman.png)

Either way, what you are seeing is an `HTTP 401 Unauthorized` response.

When you add the `ENABLE_AUTHENTICATION` option, an `{Authorize}` attribute is added to all code-generated controller classes, requiring a verifiable and valid JWT to be presented in order to access all endpoints exposed by the controllers.

If you add custom controllers to your service, you can similarly protect those operations simply by adding the `{Authorize}` attribute to your controller classes.

To access your service with authentication enabled, you must first access the new Authorization/GetToken endpoint via a POST request and include an AuthorizationRequest object (in JSON format) in the request body. As you saw earlier, the authentication code is currently hard-coded to look for a username of "username" and a password of "password". So your request body needs to look like this:

```
{
    "Username": "username",
    "Password": "password"
}
```

## Authenticating to Obtain a Token

From now on, whenever you need to interact with your service, you will need to first POST user credentials to the new GetToken endpoint to obtain a JSON Web Token, and you will need to send that token to the server in an HTTP header every time you attempt to interact with any protected parts of the service. This also means that because you need to issue a POST request to obtain a JWT and customize the HTTP headers for all requests, you will no longer be able to use a simple web browser to interact with your service, you will need to use Postman (or another similar tool) or custom code.

Here is the process for setting up a new "Get Token" request in Postman:

10. In Visual Studio, start your Harmony Core service and check the console window to ensure that it is running.

11. Start Postman and make sure you have disabled **SSL Certificate Verification**. This is necessary because you are currently using a "self-signed" SSL certificate that PostMan will not by default trust. To check this, go to `File > Settings` and look on the `General` tab. Check that the switch control next to `SSL Certificate Verification` is set to the `OFF` position.

A Postman collection is simply a way of grouping tests together, think of it as a folder. If you already have a collection that you want to use, that's OK. If not, create a new one:

12. In the top left corner, click the `New` button/drop-down and select `Collection`.

13. Enter a name for the collection, maybe `My Custom Tests`. 

You should see the new collection appear on the left side of the UI.

14. Right-click on your chosen collection, and then select the `Add Request` option.

15. Enter a name for the request: type `Get Token`.

16. Below the collection, click on the new test. It will currently say `GET  Get Token`. You should see a new tab open in the main body of the utility that looks something like this:

    ![New Postman Request](images/PostManNewTokenRequest.png)

17. The first thing you need to do is change the request from a `GET` request to a `POST` request. Do this via the drop-down immediately below where it says `Get Token`.

18. To the right, where it says `Enter request URL`, enter the URL of the new POST operation to create a customer, like this:

    ```
    https://localhost:8086/Authentication/GetToken
    ```

Next, you need to add a `Content-Type` header to tell the service that you are sending `JSON` formatted data in the body of the request.

19. Immediately below where you entered the URL, click on the `Headers` tab, and then click in the `Key` field and enter `Content-Type`. (You should get IntelliSense-style assistance.) Then click in the `Value` field in the same row and enter the MIME type `application/json`. (Again, you should get IntelliSense-style assistance.)

Your window should now look something like this:

![New Postman Request](images/PostManPartialTokenRequest.png)

The final thing you need to do is to provide the data for the new customer record that you want to create.

20. Copy this JSON data to your clipboard:

```
{
  "Username": "username",
  "Password": "password"
}
```

21. Back in Postman, click on the `Body` tab, just to the right of the `Headers` tab. Then select the `raw` radio button that appears just below the Body tab label, and paste the JSON customer data into the text control below the radio buttons.

Your window should now look something like this:

![New Postman Request](images/PostManCompleteTokenRequest.png)

22. Click the `Send` button to issue the POST request to your service. You should see a response like this:

![New Postman Request](images/PostManTokenResponse.png)

Notice that the response status is a normal HTTP 200 (OK) response, and notice the data in the response body. It looks garbled, but that's because it is encoded. That garbled data is your JSON Web Token.

23. Click somewhere in the middle of the JSON Web Token data, and then type `Ctrl + A` to select all of the token text. Then `Ctrl + C` to copy the token to your clipboard.

By default, in the sample generated environment, the token that you just generated is valid for 24 hours and can be used over and over until that time period expires.

## Using your Token to Access your Service

Now that you have a valid JSON Web Token, you can use that token to access any protected endpoints within your service. To do so, you must pass the token as a "Bearer Token" via an HTTP `Authorization header` that looks like this:

```
Authorization: Bearer <jwt_goes_here>
```

In Postman, you can specify authorization details at the individual request level by using the `Authorization` tab in the request tab set. Or, a better solution is to specify the details once, at the collection level. By default, all operations in a collection will inherit authorization information from the collection.

To configure authentication at the collection level:

24. Right-click on your Postman collection and select `Edit`.

25. In the tab that opens for your collection, select the `Authorization` tab.

26. From the drop-down under the `TYPE` label, select `Bearer Token`.

27. Paste your JWT data into the `Token` field below the `Bearer Token` selection.

28. Click the ellipsis icon in the upper right corner of the tab and select `Save` to save your changes to the collection. Then close the tab for the collection.

You should now be able to access all of the protected endpoints of your service. Bear in mind that JSON Web Tokens have a limited lifetime that is determined by your own code; in the sample code used in this tutorial, JWT's are valid for a period of 24 hours. After that time you will once again be unable to access your service until you re-visit the GetToken endpoint, obtain a new token, and update the Authorization data in your Postman collection with that new token.

## Stop the Service

29. When you are done with your testing, stop the self-hosting application.







In the example below, we assume that your service is using the Harmony Core Sample data, and has been configured to expose individual customers by primary key. If this is not the case then simply use any other protected endpoint below.

24. Right-click on your chosen collection then select the `Add Request` option.

25. Enter a name for the request. Type `Get Customer 1` and press the `Save to <CollectionName>` button.

26. Below the collection, click on the new test, it will currently say `GET  Get Customer 1`. You should see a new tab open in the main body of the utility that looks something like this:

27. To the right, where it says `Enter request URL`, enter the URL of the new operation to get a single customer, like this:

    ```
    https://localhost:8086/odata/v1/Customers(1)
    ```

Your window should now look something like this:

![New Postman Request](images/PostManGetCustomer1RequestPartial.png)

The final thing you need to do is to provide the JSON Web Token. 

28. Below where you entered the URL, select the `Authorization` tab then change the `TYPE` value to `Bearer Token` in the drop-down list.

29. To the right, you will see a field with a `Token` prompt. Click in the field and type `Ctrl+V` to paste your JSON Web Token into the field.

Your window should now look something like this, although your token data will be different:

![New Postman Request](images/PostManGetCustomer1RequestComplete.png)

30. Click the blue `Send` button.

If all is well and your token was accepted by the server, you should see an HTTP 200 (OK) response, and you should see the data for customer 1 returned in the response body, like this:

![New Postman Request](images/PostManGetCustomer1Response.png)

You should be able to use the same technique to interact with any other protected operations in your service.

