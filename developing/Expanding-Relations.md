![Harmony Core Logo](/images/logo.png)

[<Previous Topic](OData-Query-Support) | [Next Topic>](Create-Update-Delete)

# Expanding Relations

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

Another extremely powerful feature of OData services, if your repository metadata supports it by including information about relations between structures, is the ability to expose and follow relations between entities when querying.

For example, in our sample data we have customers. Each of those customers may have orders, each of which has one or more order line items, and each line items refers to an inventory item, each of which is supplied by a specific vendor.

If enabled, OData services allow you to follow these relationships when constructing queries, the result being the return of hierarchical information from multiple tables.

Let’s enable these capabilities in our services:

123.	Edit `regen.bat`, locate and un-comment the `ENABLE_RELATIONS` option then type `Ctrl + S` to save changes.

124.	From the Visual Studio menu select `Tools > Generate Code`.

Once again no additional files were generated, but additional code was generated in several areas:

* Additional properties were added to the model classes to represent relationships to other structures. Some of these properties are defined as collections of other entities (representing one-to-many relationships) while others are individual entities (representing one-to-one relationships).

* Additional code was added to the metadata classes to declare the presence of the new relation properties, and initialize them when new data objects are created.

* A new OData option (builder.Expand()) was added to the OData configuration code in the Startup class.

* Additional parameter options (support for $expand) was added to the swagger documentation.

125.	Type `Ctrl + Shift + B` to build the solution then check the `Output` window and verify that the build was successful.

126.	Press `F5` to start the hosting application.

127.	Use a browser, the API documentation or Postman to explore the new query options.

128.	Close the self-host program.

---

[<Previous Topic](OData-Query-Support) | [Next Topic>](Create-Update-Delete)

---