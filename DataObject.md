![Harmony Core Logo](images/logo.png)

# Data Objects

Data objects are the fundamental building blocks in Harmony Core. They are defined by classes that expose properties that represent fields in Synergy records. One of the main functions of the code in these classes is to manage Synergy data internally, while exposing field properties as CLS types (which are useful in a wide variety of Synergy and non-Synergy applications). 

Data object classes are usually generated (using CodeGen) from a structure in a [Synergy repository](http://docs.synergyde.com/index.htm#rps/rpsChap1Whatisrepository.htm), and they inherit from `Harmony.Core.DataObjectBase`.

Data objects wrap Synergy data so that it can be efficiently serialized and deserialized. The metadata associated with each data object enables instances to be created quickly from Synergy data. Each data object keeps track of whether it has changed, and it keeps track of the [GRFA](http://docs.synergyde.com/index.htm#lrm/lrmChap4Recordfileaddressesrfas.htm) for the record it was created from. GRFAs are useful for implementing [optimistic concurrency](Optimistic-Concurrency) and are critical to implementing most operations in Entity Framework (EF) Core.

`DataObjectBase` implements the `IComparable` interface methods that allow data objects to be sorted. Each CodeGen-generated data object is optimized to ensure that these comparisons are as fast and type-accurate as possible. The .NET Framework is unaware of Synergy types such as alpha, decimal, implied decimal, etc., so data objects provide the ability to sort based on these unknown types.

[Converters](Converters) enable the properties exposed by data objects to be converted to and from the underlying repository structure types. When building application components using Synergy .NET, you have access to the entire Microsoft .NET Framework. However, this framework is unaware of Synergy types such as alpha, decimal, and implied decimal. The classes within the `Converters` namespace provide the ability to convert between standard Synergy types and appropriate .NET types to represent that data. For example, you can easily convert between Synergy alpha and .NET `String` types.

Along with the simple converters, there are a number of advanced converters that enable you to arrange your Synergy data into types expected by modern .NET consuming code. For example, there are converters that convert between a Synergy decimal field and a `DateTime` type. Legacy systems often contain simple data that must be converted to modern types — e.g., "Y"/"N" fields that need to be converted to a `Boolean` type. 

## Validation
Data object validation is enabled by overriding `Validate` in your data objects. Because most data objects are code-generated, it is important to implement validation in a partial class in a different file to prevent code generation from overwriting your implementation. `Validate` takes an `IServiceProvider` that can be used to get access to `IFileChannelManager`, `IDataObjectProvider`, or `IDatObjectTransactionContext`, among other things. `IFileChannelManager` and `IDataObjectProvider` are useful when you need to read from an ISAM file to perform validation steps. `IDatObjectTransactionContext` can be used, for example, if you want to check all the data objects currently being modified to ensure some unrelated object is also valid or is in some way correlated. Note that `DBContext` cannot be used in validation operations because EF Core does not support recursive operations.

Validation will occur during the `DBContext.SaveChanges` operation prior to locking/writing/deleting operations. Your code should throw an exception for invalid objects. By convention, this should derive from `ValidationException`, but that is not a requirement. 

## Out-of-band object loading
For calculated fields or complex multi-part records that don't fit the EF Core relation model, you can override `LoadOwnedObjectInternal`. This method takes an `IServiceProvider` that can be used to retrieve an `IFileChannelManager` or `IDataObjectProvider`. Using these services you can efficiently load whatever data you might need from ISAM files. It's also possible to register additional services during `DBContext.OnConfiguring` if you need something else to be available to your code.

`LoadOwnedObjectInternal` is called during the materialization phase of the ef core provider just prior to registering the object with the EF Core state tracker.

## Data Object Metadata

Synergy record data is kept separately from the metadata generated about the record. This reduces the size of each `data object` and keeps the cost of construction low. `DataObjectMetadata` contains the lookups necessary to enable EF Core query models to be converted into runnable Synergy [Select](http://docs.synergyde.com/index.htm#lrm/lrmChap10SYNERGEXSYNERGYDESELECTSELECT.htm) operations.

`DataObjectMetadata` also acts as a factory for `DataObjectBase` derivatives. The CodeGen template creates a static constructor for each data object that registers its metadata against a static type lookup in `DataObjectMetadata`. This allows us to implement generic I/O handling classes like [FileIO](FileIO) and the [Harmony Core Entity Framework Provider](EntityFramework) without using reflection, even though those classes have no information on the types they are working with until runtime.

## Generating a Data Object for a Synergy Structure

A data object class can be generated using CodeGen, which combines the information from a Synergy repository structure with a provided [`data object` template file](../Templates/ODataModel.tpl).

Here is an example of generating a `data object` class for a structure named CUSTOMER:

`codegen -s CUSTOMER -t ODataModel -n MyAppServices.Models -o MyAppServices\Models -r`
