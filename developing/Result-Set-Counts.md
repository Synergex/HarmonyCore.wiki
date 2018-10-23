![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Alternate-Key-Endpoints) | [Next Topic>](Individual-Property-Endpoints)

# Result Set Counts

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

## Adding Support for Result Set Counts

[Back to top](#devpartner-2018-workshop)

OData services has an optional feature that allows operations that return a collection of entities to instead only return the count of entities that would have been returned.

Relational databases have the SELECT COUNT(COLUMN feature that very efficiently obtains the number of rows that match some query, where as in ISAM it is still necessary to run the full query in order to know the result count, but all of that work happens in the back end, and does not propagate all the way through the web service, so it can still be a useful feature to use.

The feature is used by appending /$count to the end of a query URL, but the feature must first be enabled in the service:

104.	Edit `regen.bat`, locate and un-comment the `ENABLE_COUNT` option then type `Ctrl + S` to save changes.

105.	From the Visual Studio menu, select `Tools > Generate`.

The content of the Output window will be the same as previously, but additional content has been generated into the controller classes, documentation files, etc.

* The Startup class now has a new statement builder.Count() in the OData configuration section.
* Additional endpoints were documented in the swagger file.
* Additional tests were added to the postman file.

106.	Type `Ctrl + Shift + B` to build the solution and check the `Output` window and verify that the build was successful.

107.	Press `F5` to start the hosting application.

108.	Use the API documentation or Postman to explore the new collection count endpoints.

109.	Close the self-host program.

---

[<Previous Topic](Alternate-Key-Endpoints) | [Next Topic>](Individual-Property-Endpoints)

---
