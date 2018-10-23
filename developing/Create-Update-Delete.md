![Harmony Core Logo](/images/logo.png)

[<Previous Topic](Expanding-Relations) | [Next Topic>](Custom-Endpoints)

# Create, Update and Delete

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

Everything we have done so far has resulted in endpoints that allow us to query data in a variety of ways by issuing HTTP GET requests. But many web services also allow data to be created, updated and deleted. Next we will extend our web service to support those operations.

Once again we’ll be generating additional operation methods into our web service controller classes, and once again we can control which operations are added by enabling various options within our regen script.

The operations are as follows:

HTTP METHOD | Capability
- | -
POST | Create a new entity; primary key values are automatically assigned by the service.
PUT | Replace (full update) an existing entity, creating a new one if it does not exist.
PATCH | Update an existing entity, altering specific properties only.
DELETE | Delete an entity.

129.	Edit `regen.bat` then locate and un-comment the following options

       ENABLE_PUT
       ENABLE_POST
       ENABLE_PATCH
       ENABLE_DELETE

130.	Type `Ctrl + S` to save changes.

131.	From the Visual Studio menu select `Tools > Generate Code`.

The content of the Output window will be the same as previously, but additional content has been generated into the controller classes, documentation files, etc.

132.	Type `Ctrl + Shift + B` to build the solution.

133.	Check the `Output` window and verify that the build was successful.

**STEVE: Explain what changed**

134.	Use PUT to create a new entity.

135.	Use PUT to update an existing entity.

136.	Use POST to create a new entity.

137.	Use PATCH to update an entity .

138.	Use DELETE to delete an entity.

---

[<Previous Topic](Expanding-Relations) | [Next Topic>](Custom-Endpoints)

---