![Harmony Core Logo](images/logo.png)

[<Previous Topic](Api-Documentation) | [Next Topic>](Alternate-Key-Endpoints)

# Generating Postman Tests

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

[Postman](https://www.getpostman.com) is a tool that is frequently used by web service developers; it allows them to fully interact with HTTP-based services, using all of the required HTTP methods, without writing code.

In a Harmony Core environment, if you have chosen to generate and expose OData endpoints, then you also have the option of generating Postman tests that allow you to exercise those endpoints and operations. This provides you with a quick and easy way to validating whether your REST API is behaving as expected.

To generate a postman tests file you simply need to edit the code generation batch file (`regen.bat`) and un-comment the `ENABLE_POSTMAN_TESTS` option. Having done this, make sure to save your changes to the batch file, then execute it to regenerate your code.

Having ebabled this new option you will find that one additional CodeGen command is executed:

```
    codegen -s %DATA_STRUCTURES% -ms ^
            -t ODataPostManTests ^
            -o %SolutionDir% ^
               %STDOPTS%
```

This command generates a single file containing data in the same format that Postman exports information about tests that have been defined manually via its UI. The name of the generated file is `PostManTests.postman_collection.json` and you will find it in the main solution folder of your developoment environment.

## Importing the Generated Test File

Having generated the file you can then use the `Import` function within Postman to load the tests into the UI ready for use. You can do this via the `File > Import` menu option. You should see a dialog saying `Drop Files Here` and you should notice a button saying 'Choose Files'. Ckick the button, then browse for and pick the generated tests file.

Having imported the test file you should see a new `Collection` named `Harmony Core Sample API`, and you should see the tests displayed below there, categorized by data entity type.

## Configuring Postman to Allow Self-Signed Certificates

The first time you start Postman you will need to allow communication with web sites that are using self-signed TLS certificates.

You can do this by selecting From the Postman menu select `File > Settings` from the Postman menu. You should then see a `SETTINGS` dialog containing an option `SSL Certificate Verification`. Ensure that the switch control to the right of that option is turned `OFF`.

---

[<Previous Topic](Api-Documentation) | [Next Topic>](Alternate-Key-Endpoints)

---