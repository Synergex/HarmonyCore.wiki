### CodeGen
[CodeGen](https://github.com/SteveIves/CodeGen/releases) is required for Harmony Core development. Currently the minimum CodeGen version required is 5.3.6.
### Repository Setup
* Keys must be accurately defined to match the key definition in an ISAM file exactly.
* Key definitions in repository structures must be declared in the correct sequence, with all access keys defined before any foreign keys.
* If you wish to prevent a particular field from being exposed via Harmony Core services you can add the text HARMONY_EXCLUDE to either the fields user text string or long description field in the repository. You should NOT do this for any fields which are a key segment.
* For decimal or implied decimal fields with associated format strings, you have the option to expose a formatted string value instead of the actual numeric value. To do this you can add the text HARMONY_AS STRING to either the fields user text string or long description field in the repository.

### Create Developer TLS Certificate
dotnet dev-certs https

### Trust Developer TLS Certificate
dotnet dev-certs https --trust