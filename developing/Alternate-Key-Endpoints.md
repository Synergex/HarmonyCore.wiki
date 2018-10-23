![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Postman-Tests) | [Next Topic>](Result-Set-Counts)

# Alternate Key Endpoints

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

## Adding Alternate Key Endpoints

[Back to top](#devpartner-2018-workshop)

Currently our environment allows us to read all or specific records for each of our entity types, all of which happens by accessing the underlying data files by primary key.

But it is likely that most ISAM files have several alternate keys that provide efficient access to the data in other ways, and if it made sense for the original application to be able to access the date that way, then it almost certainly makes sense for the web service to offer endpoints to allow the data to be accessed via those keys.

We’re going to enable another option in our code generation script, but this time no additional files are going to be generated, but rather the option will simply enable additional areas of code within the template files that we’re already using in order to cause additional code to be generated within those files.

98.	Edit `regen.bat`, locate and un-comment the `ENABLE_ALTERNATE_KEYS` option then type `Ctrl + S` to save changes.

99.	From the Visual Studio menu select `Tools > Generate`.

The content of the Output window will be the same as previously, but additional content has been generated into the controller classes, documentation files, etc.

* New endpoint methods were added to all controllers.
* Additional endpoints were documented in the swagger file.
* Additional tests were added to the postman file.

Let’s build and test the changes:

100.	Type `Ctrl + Shift + B` to build the solution and check the `Output` window and verify that the build was successful.

101.	Press `F5` to start the hosting application.

102.	Use the API documentation or Postman to explore the new alternate key endpoints.

103.	Switch focus to the self-host window and type `Ctrl + C` to stop the application.

---

<Previous Topic](Postman-Tests) | [Next Topic>](Result-Set-Counts)

---