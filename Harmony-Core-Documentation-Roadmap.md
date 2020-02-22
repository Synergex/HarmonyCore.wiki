![Harmony Core Logo](images/logo.png)

# Harmony Core Documentation Roadmap

We have many improvements planned for the [Harmony Core documentation wiki](https://github.com/Synergex/HarmonyCore/wiki), and we will continue to provide information about Harmony Core in other formats and forums. We plan to update existing wiki content, fill in gaps in the information presented in the wiki, add documentation for new features, publish case studies, and continue authoring [blog posts](https://www.synergex.com/blog/category/harmony-core/). The following sections in this document go into greater detail about these changes:

- [Harmony Core Documentation Roadmap](#harmony-core-documentation-roadmap)
  - [General Wiki Update](#general-wiki-update)
  - [New Wiki Content](#new-wiki-content)
  - [Updates for Issues on GitHub](#updates-for-issues-on-github)
  - [Harmony Core Blog Posts and Case Studies](#harmony-core-blog-posts-and-case-studies)

## General Wiki Update

Much of the content in the documentation wiki was taken from the 2018 DevPartner Conference. Many features and new approaches have been introduced since then, so we plan to revise existing content to reflect these changes.

## New Wiki Content

We plan to add the following topics to fill in gaps in the information provided by the Harmony Core documentation wiki. Some other topics we plan to add are listed in [Updates for Issues on GitHub](#Updates-for-issues-on-github) below.

Tutorial topics:
* Calling a Harmony Core (OData) web service from Synergy code using `HttpClient` or the Synergy HTTP API
* Exposing a traditional Synergy routine using Traditional Bridge
* Standalone use of EF Core, with an example that shows what happens when a transaction fails
* Custom file I/O examples (perhaps with information on custom file name mapping)

Reference and procedure topics:
* Keeping NuGet packages up to date
* Keeping templates up to date
* Changing generated code
* Versioning with NuGet
* Hosting in IIS
* Understanding long description codes for Repository, including a list of all the codes, what they do, and where you should use them (e.g., SAMPLE_DATA, HARMONY_ROLES, HARMONY_AUTHENTICATE) 
* Isolating code from other instances of the same code
* Optimistic concurrency
* API versions
* Dependency injection (an overview of dependency injection along with a list of services that Harmony Core commonly offers and consumes when using dependency injection)
* Adding controllers (i.e., creating new resources)

"Deep dives" (topics that go beyond basic Harmony Core development tasks):
* Flow of translation from Entity Framework Core to `PreparedQuery`
* Execution of prepared query and materialization of returned data objects
* `AssemblyLoadContext` isolation (where DLLs are loaded, restrictions, etc.)
* Relations and multi-segment keys and how Entity Framework Core ties it all together
* OData EDM model construction and routing

We also plan to add Harmony Core class and interface documentation. 

## Updates for Issues on GitHub

We plan to update the documentation wiki for the following GitHub Issues:
* [Issue #139](https://github.com/Synergex/HarmonyCore/issues/139) – Add information on integrating Synergy DBL code formerly used with *xf*ServerPlus.
* [Issue #130](https://github.com/Synergex/HarmonyCore/issues/130) – Provide guidance for validating data relationships when using PUT, PATCH, and POST operations. 
* [Issue #62](https://github.com/Synergex/HarmonyCore/issues/62) – Provide guidance for setting up relations for data with tag fields.
* [Issue #18](https://github.com/Synergex/HarmonyCore/issues/18) – Provide documentation and a sample project for a web service secured with WS-Federation. 
* [Issue #9](https://github.com/Synergex/HarmonyCore/issues/9) – Add a “quick start” topic for replacing underlying file I/O routines with custom routines. 
* [Issue #6](https://github.com/Synergex/HarmonyCore/issues/6) – Provide an example of a client generated with Swagger.

## Harmony Core Blog Posts and Case Studies

We will continue adding blog posts (which include posts with Office Hours videos) to our [Harmony Core Blog](https://www.synergex.com/blog/category/harmony-core), and we plan to publish two case studies in the first quarter of 2020.