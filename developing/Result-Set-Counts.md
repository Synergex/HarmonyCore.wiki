![Harmony Core Logo](images/logo.png)

[<Previous Topic](Alternate-Key-Endpoints) | [Next Topic>](Individual-Property-Endpoints)

# Enabling Result Set Counts

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

OData services have an optional feature that allows operations that return a collection of entities to instead only return the number of entities in a particular result set. This is concepually similar to the SQL `SELECT COUNT` operation.

Remember though that underlying data is still held within ISAM or relative files; it's still necessary to run the full query in order to determine the result count, but at least all of that work happens in the back end environment and does not propagate all the way through the web service. Because of this it can still be a useful feature.

To obtain the count of a result set a consumer appeands `/$count` to the end of a query URL, but in order to be supported you must first enabled the capability in your REST API. That is done by editing the code generation batch file (`regen.bat`) and removing the comment from the `ENABLE_COUNT` line.

Having done this, make sure you save your changes to the batch file, then execute it to regenerate your code.

The `ENABLE_COUNT` option doen't cause any additional files to be generated, but does cause additional content to be generated into various files, specifically:

* A new statement `builder.Count()` is added to the OData configuration section of the `Startup` class in the `Services` project.
* Additional endpoints are documented in the [swagger file](Api-Documentation), if enabled.
* Additional tests were added to the [postman file](Postman-Tests), if enabled.

If you build the new code and then run the self host program, you should be able to interact with the additional endpoints.

> **NOTE:** At the time of writing (mid October 2018) there is a known issue with $count functionality that is currently causing it to only work with the main collection endpoint of each entiry. This is documented in [Issue #38](https://github.com/Synergex/HarmonyCore/issues/38).

---

[<Previous Topic](Alternate-Key-Endpoints) | [Next Topic>](Individual-Property-Endpoints)

---
