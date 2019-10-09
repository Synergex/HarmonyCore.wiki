![Harmony Core Logo](images/logo.png)

##  Missing Technology Topics
We plan to add wiki pages on the following topics:
* Dependency injection - We need an overview of dependency injection along with a list of services that Harmony Core commonly offers and consumes when using dependency injection.
* Converters - We have some interesting converters available for formatting data. We need to document the impact and interactions these have with EF Core and (by extension) OData filter queries. 
## Missing Quick Start Tutorials
We plan to add tutorials that walk through the following processes:
* Calling a Harmony Core (OData) web service from Synergy code using HttpClient or the Synergy HTTP API 
* Exposing a traditional Synergy routine using Traditional Bridge
* Standalone use of EF Core, with an example that shows what happens when a transaction fails
* Custom FileIO examples (perhaps with information on custom file name mapping)
## Missing Process and Reference Documentation
We plan to add information on the following topics:
* Keeping NuGet packages up to date
* Keeping templates up to date
* Changing generated code
* Versioning with NuGet
* Hosting in IIS
* Understanding long description codes for Repository (a table, perhaps, listing all the codes, what they do, and where you should use them - e.g., `SAMPLE_DATA`, `HARMONY_ROLES`, `HARMONY_AUTHENTICATE`)
## Deep Dives
We plan to add the following "deep dives" (i.e., topics that go beyond basic Harmony Core development tasks):
* Flow of translation from Remotion LINQ Query Model to `PreparedQuery`
* Execution of prepared query and materialization of returned `DataObjects`
* `AssemblyLoadContext` isolation (where do DLLs get loaded, restrictions, etc.)
* Relations, multi-segment keys and how EF Core ties it all together
* OData EDM model construction and routing