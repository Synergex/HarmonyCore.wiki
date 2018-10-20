![Harmony Core Logo](images/logo.png)

# Repository Setup

---

Before you can generate code into your Harmony Core development environment you must configur your repository so that it completely and accurately describes. Your repository must contain at least:

* Structure definitions (record layous) associated with the data files that your REST API will expose. Each structure definition should include:
    * Field names, data types and sizes.
    * Key definitions.
    * Tag definitions (for structures associated with multi record format files).
    * Relation definitions that declare the relationships from the fields / keys in the current structure, to keys in other structures.

* File definitions for all data files to be exposed via your REST API. Each file definition must include:
    * A file specification that includes the logical name used to determine the location of the file.
    * Assignments to all structure(s) that define the record layout(s) stored in the file. 

---

## Defining Fields

Repository allows a lot of metadata relating to fields to be defined, but most of that metadata is really only used by UI Toolkit applications. In order to support code generation for Harmony Core, you only need to define the following field characteristics:

* Field name and description
* Data type and size (and precision for implied decimal fields)
* Array dimensions (for array fields)
* Required flag (causes the corresponding property to be decorated with a `{Required}` data annotation attribute)
* Read only flag (causes the set method of the corresponding) property to throw an exception if used)

### Overlay Fields

By default CodeGen excludes overlay fields when processing structures, so by default only non-overlay fields are exposed as data model properties, and only real fields can be used as key segments.

If a structure includes overlay fields that must be exposed as model class properties, or contains overlay fields that are used to define key segments, then the Harmony Core code generation environment has an option to enable the inclusion of overlay fields. If necessary this option can be enabled by removing the **`rem`** comment from the **`ENABLE_OVERLAYS`**.

It is best not to enable overlays unless you really need to, because the result is that parts of the synergy record are exposed by more that one property, which can be confusing. So before enabling overlays, think about whether it is possible to re-organize the structure in some other way to achieve the desired outcome without the use of overlays.

### Excluding Fields

If you wish to prevent a particular field from being exposed via Harmony Core services you can add the text **`HARMONY_EXCLUDE`** to the fields long description. You must NOT exclude fields that are used as key segments.

### Formating Numeric Fields

If a structure includes decimal or implied decimal fields that have display format strings you can choose to expose the field as a formatted string property instead of the actual numeric value.

This option is enabled by adding the text **`HARMONY_AS STRING`** to the fields long description.

### Restricting Field Visibility

If you intend to enable user authentication or authorization in your REST API then you can optionally restrict the visibility of individual fields in one of two ways.

To restrict the visibility of a field to only authenticated users you can add the text **`HARMONY_AUTHENTICATE`** to the fields long description.

To restrict the visibility of a field to only authenticated users who are members of one or more roles you can add the text **`HARMONY_ROLES=role1,role2;`** to the fields long description.

Note that field visibility restrictions will only be effective if both the **`ENABLE_AUTHENTICATION`** and **`ENABLE_FIELD_SECURITY`** code generation options are enabled in regen.bat.

---

## Defining Keys

Key definitions in repository structures must be declared in the correct sequence, with all access keys defined before any foreign keys.

---

## Defining Relations

Defining relations is not mandatory, but much of the power of OData queries is derived from the ability to "drill down" into related data, and this feature will not be available unless the relationships are defined in the repository.

A relationship is defined by declaring that a a key in the current structure is associated with a key in some other structure.

Occasionally you may come across a situation where a logical relationship exists, but there is no source key in the local structure to enable the relationship to be defined. To address this situation you should declare a **`foreign key`** in the local structure. A foreign key is a "pretend" key that only exists for the purposes of defining a relationship to a key in another structure.

If you define any foreign keys you should ensure that they are deifned AFTER any real (access) keys that are defined.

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

Continue with [Creating a Development Solution](Development-Solution)

---