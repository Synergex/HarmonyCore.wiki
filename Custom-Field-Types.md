![Harmony Core Logo](images/logo.png)

# Custom Field Types

In this topic:
* [Introduction to Custom Fields](#introduction-to-custom-fields)
* [Declaring Custom Fields](#declaring-custom-fields)
* [Custom Field Converters](#custom-field-converters)

## Introduction to Custom Fields

Custom fields are special fields that typically require some kind of special processing or formatting in order that they become readable or meaningful to an external consumer, or so that they comply with accepted modern standards.

For example, some applications store Boolean values in an A1 field with a value of Y representing true and a value of N representing false. When this type of field is exposed through a modern REST API it would be desirable to expose the value as an actual Boolean value. And in addition, it is desirable to allow consumers of the API to specify a Boolean value when performing operations like CREATE or UPDATE, and have the value translated to the appropriate Y or N values.

## Declaring Custom Fields

Custom fields are declared in the repository by adding special tokens that CodeGen are detected and processed by the Harmony Core customizations to CodeGen. To declare a field as a custom field you must add special token in the fields user defined text or long description fields, like this:
```
HARMONYCORE_CUSTOM_FIELD_TYPE=YnBoolean;
```
This token declares that the field is a custom field of the type **YnBoolean**. The beginning part of the token MUST be specified in uppercase and the semi-colon following the name of the custom type is required.


## Custom Field Converters

