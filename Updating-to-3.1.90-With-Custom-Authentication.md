![Harmony Core Logo](images/logo.png)

# Updating to 3.1.90 With Custom Authentication

Prior to version 3.1.90, implementing custom authentication was a completely manual process, and we have assisted several developers to implement such a solution following a similar pattern.

In version 3.1.90 we added the ability to implement custom authentication via initial code generation, and while the implementation is very similar to the previously used manual pattern, we did make some small improvements that will require you to make some small changes to your current environment.

## Edit UserDefinedTokens.tkn

Look for any user defined tokend in the file where the name starts with `<CUSTOM_JWT_`. Depending on the implementation you should find some or all of these tokens:

```
<CUSTOM_JWT_ISSUER>
<CUSTOM_JWT_AUDIENCE>
<CUSTOM_JWT_SECRET>
<CUSTOM_JWT_KEYGEN>
```

1. Note the value of the `<CUSTOM_JWT_ISSUER>` token.
2. Note the value of the `<CUSTOM_JWT_AUDIENCE>` token.
3. Remove all of the tokens from the file.
4. Save the file.

## Rename AuthTools.dbl to AuthenticationTools.dbl

In the `Services.Controllers` project you will find a file named AuthTools.dbl that contains a static class named `AuthTools`. 

1. Rename the file to `AuthenticationTools.dbl`.
2. Edit the file and rename the class to `AuthenticationTools`.
3. Add the following two new methods to the top of the class:

```
    public static method GetIssuer, string
    proc
        ;TODO: Set the name of the "issuer" of the JWT. This is frequently the name of an organization.
        mreturn "MyCompany"
    endmethod

    public static method GetAudience, string
    proc
        ;TODO: Set the name of the "audience" of the JWT. This is frequently the name of an API or service.
        mreturn "MyApi"
    endmethod

``` 

4. Replace the text "MyCompany" with the previous value of the `<CUSTOM_JWT_ISSUER>` token.
5. Replace the text "MyApi" with the previous value of the `<CUSTOM_JWT_AUDIENCE>` token.
6. Save the file
