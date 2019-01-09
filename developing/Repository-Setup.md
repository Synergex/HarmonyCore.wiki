![Harmony Core Logo](images/logo.png)

[<Previous Topic](Environment-Setup) | [Next Topic>](Development-Solution)

# Repository Setup

---

Before you can generate code into your Harmony Core development environment you must configure your repository so that it completely and accurately describes your record layouts and data files. Your repository must contain at least:

* STRUCTURE definitions (record layous) associated with the data files that your REST API will expose. Each structure definition should include:
    * Field names, data types and sizes.
    * Key definitions.
    * Tag definitions (for structures associated with multi record format files).
    * Relation definitions that declare the relationships from the fields / keys in the current structure, to keys in other structures.

* FILE definitions for all data files to be exposed via your REST API. Each file definition must include:
    * A file specification that includes the logical name used to determine the location of the file.
    * Assignments to all structure(s) that define the record layout(s) stored in the file. 

---

## Defining Structures

All structures must be declared either as type `DBL ISAM` or `RELATIVE`. Structures defined as `ASCII` or `USER DEFINED` are not currently supported.

ISAM structures must have at least a primary key defined. Relative structures will have a virtual key named `RecordNumber` (int) defined in generated data model classes.

By default all structures will have all enabled operation endpoints made available. For example, if the `POST` operation is enabled (via `ENABLE_POST` in the code generation batch file, regen.bat) then all exposed structures will have a POST endpoint.

If you wish to override this behavior on a structure by structure basis then you can do so by adding speciual "token values" in a structures user defined text or long description fields, as follows:

```
    NO_GET_ALL_ENDPOINT
    NO_GET_ENDPOINT
    NO_POST_ENDPOINT
    NO_PUT_ENDPOINT
    NO_PATCH_ENDPOINT
    NO_DELETE_ENDPOINT
    NO_ALTERNATE_KEY_ENDPOINTS
    NO_PROPERTY_ENDPOINTS
```

Adding any of these values in the manner described causes that type of endpoint to be excluded from the controller that is generated for the structure.

---

## Defining Fields

Repository supports entering a lot of metadata relating to fields, but most of that data is only really used by UI Toolkit applications.

To support code generation for Harmony Core you only need to define the following field attributes:

* Field name and description.
* Data type and size, and precision for implied decimal fields.
* Array dimensions for array fields.
* Required flag (causes the corresponding property to be decorated with a `{Required}` data annotation attribute).
* Read only flag (causes the set method of the corresponding) property to throw an exception if used).

### Overlay Fields

By default CodeGen excludes overlay fields when processing structures. So by default only non-overlay fields will be exposed as data model class properties, and only real fields will be usable as key segments.

If a structure includes overlay fields that must be exposed as model class properties, or that are used to define key segments, then the Harmony Core environment has an option to enable the inclusion of overlay fields when generating model and metadata classes.

If really necessary, this option can be enabled by removing the `rem` comment from the `ENABLE_OVERLAYS`.

It is always best not to enable overlays unless you really need to. Exposing overlays results in parts of the underlying record being exposed by more that one property, which can be really confusing.

Before enabling overlays think about whether it is possible to re-organize the structure in some other way to achieve the desired outcome without the use of overlays. If not, go ahead and enable overlays.

### Excluding Fields

If you wish to prevent a particular field from being exposed via Harmony Core endpoints then you can add the text `HARMONY_EXCLUDE` to the fields long description. You must NOT exclude fields that are used as key segments.

### Formating Numeric Fields

If a structure includes decimal or implied decimal fields that have display format strings you can choose to expose the field as a formatted string property instead of the actual numeric value.

This option is enabled by adding the text `HARMONY_AS STRING` to the fields long description.

### Restricting Field Visibility

If you intend to enable user authentication or authorization in your REST API then you can optionally restrict the visibility of individual fields in one of two ways.

To restrict the visibility of a field to only authenticated users you can add the text `HARMONY_AUTHENTICATE` to the fields long description.

To restrict the visibility of a field to only authenticated users who are members of one or more roles you can add the text `HARMONY_ROLES=role1,role2;` to the fields long description.

Note that field visibility restrictions will only be effective if both the `ENABLE_AUTHENTICATION` and `ENABLE_FIELD_SECURITY` code generation options are enabled in regen.bat.

---

## Defining Keys

Key definitions in repository structures must be declared in the correct sequence, with all access keys defined before any foreign keys.

### Defining Keys When Tags are Present

When tags are used to identify record types in multi-record format files the key that we are targeting in the "to structure" will typically be prefixed with the tag character, but the source key in the "from" structure typically won't have that same prefix.

In this case we add a foreign key that includes the tag value as a literal segment, followed by the segment(s) of the key being targeted in the "to structure". There are two options for how to name the new foreign key:

1. We name the foreign key "FK_" followed by the name of the access key related to the same segment(s) in the "from" structure.

2. We name the foreign key "FK_" followed by any arbitrary name, and we name the associated access key in the new foreign key description field.

For example, imagine an ORDER file where the primary key is the literal value "O" followed by a D8 order number. Items for the order are stored in an ORDER_LINE file where the primary key is the literal value "L" followed by a D8 order number and a D3 line item number.

In the repository the primary key on the ORDER structure is named ORDER_NUMBER and has two segments, an A1 field representing the tag value "O" for each record and a D8 field representing the order number.

The primary key in the ORDER_LINE structure is named ORDER_LINE and would be similarly defined, this time with three segments; an A1 field containing the tag value "L" for each record, a D8 field representing the order number and a D3 field representing the line item number.

Despite the fact that keys are present in both structures, it is not possible to express the two RELATIONs between the structures (one from ORDER to ORDER_LINE and one from ORDER_LINE back to ORDER) using these keys because of the presence of the tag prefix fields.

To resolve this, for Harminy Core, we must define two foreign keys, one in each structure, and use these foreign keys to express the RELATIONs between the two structures.

The foreign key in the ORDER structure would be named FK_ORDER_NUMBER (because the access key is named ORDER_NUMBER) and would contain two segments, a literal value "L" and a D8 field representing the order number. This key provides for a "one to many" partial key match in the ORDER_LINE file that identifies all ORDER_LINE records for a single ORDER record.

The foreign key in the ORDER_LINE structure would be named FK_ORDER_LINE (because the access key is named ORDER_LINE) and would contain two segments, a literal value "O" and a D8 field representing the order number. This key provides for a "one to one" key match in the ORDER file that identifies the ORDER record associated with each ORDER_LINE record.

Harmony Core considers the relationship to be a "one to many to one" (or type D) relationship, because one ORDER can have multiple ORDER_LINE records, each of which has one associated ORDER record.

---

## Defining Relations

Defining relations is not mandatory, but much of the power of OData queries is derived from the ability to "drill down" into related data, and this feature will not be available unless the relationships are defined in the repository.

A relationship is defined by declaring that a a key in the current structure is associated with a key in some other structure.

Occasionally you may come across a situation where a logical relationship exists, but there is no source key in the local structure to enable the relationship to be defined. To address this situation you should declare a `foreign key` in the local structure. A foreign key is a "pretend" key that only exists for the purposes of defining a relationship to a key in another structure.

If you define any foreign keys you should ensure that they are deifned AFTER any real (access) keys that are defined.

When defining relations you should also bear in ming which structures are included in your Harmony Core code generation environment. For a relation to be useful and usable then the structure that the relation targets must also be included in the code generation environment, and further the code must be generated at the same time (in the same run of CodeGen). If you break apart your code generation into multiple CodeGen tasks then it is important to process all structures with relationships at the same time. The templates are configured in such a way that if a relation is encountered that targets a structure for which code is not CURRENTLY being generated, that relation will be ignored.

## Harmony Core Relation Types

Harmony Core categorizes the relationships between data structures into five specific types:

#### Many to One to Many (Type A)

Many records in the "from file" are associated with a sigle record in the "to file", and a reverse relationship is present.

#### One to One to One (Type B)

Each record in the "from file" is associated with one record in the "to file", and a reverse relationship is present.

#### One to One (Type C)

Each record in the "from file" is associated with one record in the "to file", but no reverse relationship is present.

#### One to Many to One (Type D)

Each record in the "from file" is associated with one or more records in the "to file", and a reverse relationship is present.

#### One to Many (Type E)

Each record in the "from file" is associated with one or more records in the "to file", but no reverse relationship is present.

---

## Defining Tags

Tags are the mechanism that allows the identification of multiple structure (record) definintions that are assigned to a single data file.

If you have a file that has multiple types of records stored within it then you will need to define a separate structure to declare each of those record types. And each of those structures must include a tag expression. In most cases there will be a field that is common to all of the multiple structures, and the value of that field identifies the different types of records. So a typical tag expression would be something like:

```
    RECORD_TYPE .EQ. "A"
```

---

## Defining Files

As with fields, file definitions only require fairly minimal information to be defined. You are required to name each file definition and provide a description, and "open filename", which is where you provide the actual file specification of the file to be opened.

It is important that this file specification is a full reference to the file spec, generally including a "logical name" that defined the location of the file. For example:

```
    DAT:customer.ism
```

If your repository does not contain actual file specifications, perhaps because you have multiple data sets and need to determine the actual file specification at runtime, then you will need to provide custom code to resolve full file specifications as needed. Refer to [file specs at runtime](Runtime-File-Specs) for additional information.

---

[<Previous Topic](Environment-Setup) | [Next Topic>](Development-Solution)

---