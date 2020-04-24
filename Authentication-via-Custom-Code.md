![Harmony Core Logo](images/logo.png)

# Authentication via Custom Code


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

* The additional namespace `Microsoft.AspNetCore.Authorization` is imported into all controller classes.
* All controller classes are decorated with an `{Authorize}` attribute.
  * If xfServerPlus Migration is enabled then similar changes are made in all `InterfaceController classes`.
* If [Postman tests](Postman-Tests) are being generated then additional operations which are examples of obtaining access tokens are added to the generated Postman tests file.
* Three additional namespaces `Microsoft.AspNetCore.Authorization`, `Microsoft.AspNetCore.Authentication.JwtBearer` and `Microsoft.IdentityModel.Tokens` are imported into the `Startup` class in the `Services` project.
* Additional code is generated into the `Startup.ConfigureServices` and `Startup.Configure` methods.

## Testing the new Functionality
