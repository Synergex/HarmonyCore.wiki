![Harmony Core Logo](images/logo.png)

# Adding Create Endpoints

Create operations are invoked when a client sends an HTTP POST request to the main collection endpoint of an entity, and cause a new entity to be created. The primary key value for the new entity will be automatically assigned by custom code that you must provide.

When performing an HTTP POST there are several requirements that the client must comply with in order for a new entity to be created:

* Include the data representing the new entity, excluding primary key information, but including at least valid data any other required fields, must be provided in JSON format in the body of the HTTP request.
* Include an HTTP request header named **Content-Type** that identifies the type of data being sent in the request body as being of type **application/json**.
* Include an HTTP request header named **Content-Length** that specifies the length of the data (in bytes) being sent in the request body. Note that some client tools may add this header automatically.

If you need to create a new entity but have the primary key value for the new entity provided by the client, use an [Upsert operation](Adding-Upsert-Endpoints) instead.

## Enabling Create Endpoints

***
**IMPORTANT**: Before enabling create endpoints you MUST have completed the [Adding a Primary Key Factory Class](Primary-Key-Factory-Class) step.
***

## Generating the Code

## What Changed

## Building the Project

## Testing the New Functionality



***
> Next topic: [Adding Upsert Endpoints](Adding-Upsert-Endpoints)
***
