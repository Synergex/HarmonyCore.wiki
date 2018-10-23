![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Api-Documentation) | [Next Topic>](Alternate-Key-Endpoints)

# Postman Tests

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

## Generating Postman Tests

[Back to top](#devpartner-2018-workshop)

Another tool frequently used by developers to interact with HTTP-based services is an application called Postman. If you don’t already have it installed, you might want to download it from https://www.getpostman.com 

**STEVE: DEMONSTRATE POSTMAN**

87.	Edit `regen.bat` then locate and un-comment the `ENABLE_POSTMAN_TESTS` option then type `Ctrl + S` to save changes.

Enabling this option causes one additional CodeGen command to be executed:

        codegen -s %DATA_STRUCTURES% -ms ^
                -t ODataPostManTests ^
                -o %SolutionDir% ^
                   %STDOPTS%

This command generates a single file, this time containing data in the same format that Postman exports information about tests that have been defined in the UI. It is possible to import these tests from the generated file into the Postman UI for use.

88.	Select `Tools > Generate Code` from the menu. The content of the `Output` window should end with:

            Task complete, 1 file generated.

            - PostManTests.postman_collection.json

We just generated was a JSON file that conforms to the structure of a Postman export file. We can import that file into Postman in order to add tests for our environment.

89.	Start Postman

The first time you start Postman you will need to configure it to enable communication with web sites that are using self-signed TLS certificates.

90.	From the Postman menu select `File > Settings`.

91.	Ensure that the `SSL Certificate Verification` option is turned `OFF`.

92.	Close the settings window

Now we can import our test definitions

93.	From the Postman menu select `File > Import`.

94.	Click the `Choose Files` button

95.	Browse to your `HarmonyCoreWorkshop` folder, select the file `PostManTests.postman_collection.json` and click `Open`.

You should now see a new tests collection named Harmony Core Sample API and below it are several tests you can use. Note that you need to provide data in several places, for example in URL parameters and sometimes in the body of requests.

**STEVE: Demonstrate basic functionality**

96.	Close Postman

97.	Switch to the console application that is hosting the services and type `Ctrl + C` to close the application.

If you want to continue using Postman for testing during the remainder of the workshop then each time we make a change you will need to re-import the Postman tests, like we just did. This is because additional information is generated to the file as we enable more and more optional features.

---

[<Previous Topic](Api-Documentation) | [Next Topic>](Alternate-Key-Endpoints)

---