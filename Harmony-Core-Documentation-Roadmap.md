##  Missing technology documentation
* Adapters - These are used as a bridge between user code that doesn't support the IQueryable interface and the external odata protocol. It enables you to translate match fields, or field sets, range fields and parameters including optional parameters. The user code ends up taking a single argument, defined as a class with attributes to describe how the contained properties should be filled by the adapter. If the adapter class doesnt have a place for all of the user supplied filters they will still be applied but it will happen after the user code has run so its best to have most of your filter criteria in the adapter class.
* JSON-RPC 2.0 - The traditional bridge code has been changed to use a JSON-RPC 2.0 protocol with a content type/length qualifier. This extension is identical to what is used by the Language Server Protocol created by microsoft and on the .Net side is implemented using their JSON-RPC client. Documentation will need to be updated to reflect this change
* Dependency Injection - This needs to have an overview of why and what we use dependency injection for along with a list of the services we commonly offer/consume using dependency injection.
* Converters - We have some interesting converters available for formatting and unformatting data. This needs to cover the impacts and interactions this has with EF core and by extension odata filter queries. 
## Missing Quick start tutorials
* Calling a harmony core (odata) web service from synergy code using HttpClient or the Synergy Http API. 
* Exposing a traditional synergy routine using Traditional Bridge
* Standalone usage of EF core, with an example to show what happens when a transaction fails
* Custom FileIO examples,this might be a good place to put custom file name mapping stuff
## Missing Process documentation
* How to stay up to date with nuget packages
* How to stay up to date with Templates
* What to do when you need to change generated code
* Versioning with nuget
* Hosting in IIS
* Long description codes for Repository. A Table perhaps, listing all of the codes what they do and where you should use them. Examples are `SAMPLE_DATA`, `HARMONY_ROLES`, `HARMONY_AUTHENTICATE`
## Deep Dives
* Flow of translation from Remotion Linq Query Model to `PreparedQuery`
* Execution of Prepared query and Materialization of returned `DataObjects`
* `AssemblyLoadContext` Isolation where do dlls get loaded, why and what are the restrictions
* Relations, Multi segment keys and how EF Core ties it all togeather
* OData EDM Model construction and routing