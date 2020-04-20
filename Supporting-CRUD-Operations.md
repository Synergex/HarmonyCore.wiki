![Harmony Core Logo](images/logo.png)

# Supporting CRUD Operations

Everything that has been discussed so far has been related to endpoints that allow data to be queryied in a variety of ways by issuing HTTP GET requests. But many web services also allow data to be created, updated and deleted. This topic explores how to extend our generated web service to support those operations.

Once again we’ll be generating additional operation methods into our web service controller classes, and once again we can control which operations are added by enabling various options within our regen script.

The operations are as follows:

| HTTP METHOD | Capability  |
| ----------- | ----------- |
| POST        | Create a new entity; primary key values are automatically assigned by the service. |
| PUT         | Replace (full update) an existing entity, creating a new one if it does not exist. |
| PATCH       | Update an existing entity, altering specific properties only. |
| DELETE      | Delete an entity. |

Each of these operation types can be individually enabled via options in the code generation batch file.

***
> Next topic: [Adding Create Endpoints](Adding-Create-Endpoints)
***
