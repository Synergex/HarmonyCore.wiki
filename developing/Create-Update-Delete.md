![Harmony Core Logo](images/logo.png)

[<Previous Topic](Expanding-Relations) | [Next Topic>](Custom-Endpoints)

# Create, Update and Delete

---

> Before implementing this feature you must have [created a development solution](Development-Solution) and generated a [basic environment](Basic-Environment).

---

Everything that has been discussed so far has been related to endpoints that allow data to be queryied in a variety of ways by issuing HTTP GET requests. But many web services also allow data to be created, updated and deleted. This topic explores how to extend our generated web service to support those operations.

Once again we’ll be generating additional operation methods into our web service controller classes, and once again we can control which operations are added by enabling various options within our regen script.

The operations are as follows:

| HTTP METHOD | Capability  |
| ----------- | ----------- |
| POST        | Create a new entity; primary key values are automatically assigned by the service. |
| PUT         | Replace (full update) an existing entity, creating a new one if it does not exist. |
| PATCH       | Update an existing entity, altering specific properties only. |
| DELETE      | Delete an entity. |

Each of these operations can be enabled individually by editing the code generation batch file (`regen.bat`) and removing the comment comment from one or more of the following options:

       ENABLE_PUT
       ENABLE_POST
       ENABLE_PATCH
       ENABLE_DELETE

Having enabled the options that you requirs, save the changes to the batch file and execute it to regenerate your code.

The content of the Output window will be the same as previously, but additional content has been generated into the controller classes, documentation files, etc.

## The PUT Method

Use PUT to update an existing entity.

Use PUT to create a new entity.

## The POST Method

Use POST to create a new entity.

## The PATCH Method

Use PATCH to update an entity .

## The DELETE Method

Use DELETE to delete an entity.

---

[<Previous Topic](Expanding-Relations) | [Next Topic>](Custom-Endpoints)

---