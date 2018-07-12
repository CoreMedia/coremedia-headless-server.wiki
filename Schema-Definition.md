# Schema Definition

The GraphQL schemas used by CaaS are created from YAML definition files.
Each file describes a GraphQL interface or object type with its inheritance and fields.
It is best practice to define an interface and object type for each used CoreMedia content type and only define fields within the interface type (this is automatically done when using the [*Schema Generator*](Schema-Generator)).
 

## Interface Types

**Type Descriptor**: `!InterfaceType`

**Properties**:

  * **`name`**: The type's name.
  * **`parents`**: The type's parent interface type.
  * **`fields`**: A list of defined fields.

**Example**:

```yaml
!InterfaceType
name: CMLocalized
parents:
  - CMObject
fields:
  - !ContentProperty
    name: languageId
    sourceName: (locale)
    typeName: String
```


## Object Types

**Type Descriptor**: `!ObjectType`

**Properties**:

  * **`name`**: The type's name.
  * **`parent`**: The type's parent object type.
  * **`interfaces`**: A list of interfaces the type implements.
  * **`fields`**: A list of defined fields.

**Example**:

```yaml
!ObjectType
name: CMLocalizedImpl
parent: CMObjectImpl
interfaces:
  - CMLocalized
```


## Fields

Fields are split into generic accessors to (scalar) UAPI content properties and methods and specialized accessors for complex types, i.e. richtext or link lists, or services.


### Constant

**Type Descriptor**: `!Constant`

**Properties**:

  * **`name`**: The field's name.
  * **`value`**: The Spring bean's name.
  * **`typeName`**: The returned value's type.

**Example**:

```yaml
- !Constant
  name: tag
  value: ROOT
  typeName: String
```

A field with a constant scalar value.


### Bean Property

**Type Descriptor**: `!Property`

**Properties**:

  * **`name`**: The fields's name.
  * **`sourceName`**: Optional path expression for the retrieving the value from the source object. The field's name is used if this property is not set.
  * **`typeName`**: The returned value's type.
  * **`nonNull`**: Optional constraint for the returned value.
  * **`directives`**: Optional list of directives to apply.

**Example**:

```yaml
- !Property
  name: _name
  sourceName: name
  typeName: String
  nonNull: true
```


### Content Property

**Type Descriptor**: `!ContentProperty`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the value from the source object.
  * **`fallbackSources`**: Optional list of path expressions for the retrieving the value if the default source yields an *empty* value.
  * **`typeName`**: The returned value's type.
  * **`nonNull`**: Optional constraint for the returned value.
  * **`directives`**: Optional list of directives to apply.

**Example**:

```yaml
- !ContentProperty
  name: title
  sourceName: (title)
  typeName: String
```


### Blob

**Type Descriptor**: `!Blob`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the value from the source object.
  * **`fallbackSources`**: Optional list of path expressions for the retrieving the value if the default source yields an *empty* value.
  * **`nonNull`**: Optional constraint for the returned value.
  * **`directives`**: Optional list of directives to apply.

**Example**:

```yaml
- !Blob
  name: data
  sourceName: (data)
```

The GraphQL object type of a blob is fixed and contains the following attributes:

  * **`contentType`**: The blob's MIME type.
  * **`size`**: The blob's size in bytes. 


### Richtext

**Type Descriptor**: `!Richtext`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the value from the source object.
  * **`fallbackSources`**: Optional list of path expressions for the retrieving the value if the default source yields an *empty* value.
  * **`typeName`**: For now must be set to `String`. 
  * **`nonNull`**: Optional constraint for the returned value.
  * **`directives`**: Optional list of directives to apply.

**Example**:

```yaml
- !Richtext
  name: detailText
  sourceName: (detailText)
  typeName: String
```

See [Richtext](Richtext) for processing CoreMedia richtext properties. 


### Link

**Type Descriptor**: `!Link`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for retrieving the link list property value from the source object. The first element (if any) from the list ist returned.
  * **`fallbackSources`**: Optional list of path expressions for the retrieving the value if the default source yields an *empty* value.
  * **`typeName`**: The returned value's interface/object type.
  * **`nonNull`**: Optional constraint for the returned value.
  * **`directives`**: Optional list of directives to apply.

**Example**:

```yaml
- !Link
  name: picture
  sourceName: (pictures)
  typeName: CMPicture
```


### Link list

**Type Descriptor**: `!Linklist`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the link list property value from the source object.
  * **`fallbackSources`**: Optional list of path expressions for the retrieving the value if the default source yields an *empty* value.
  * **`typeName`**: The returned value's list type (the interface/object type prefixed with `List:`).
  * **`nonNull`**: Optional constraint for the returned value.
  * **`directives`**: Optional list of directives to apply.

**Example**:

```yaml
- !Linklist
  name: pictures
  sourceName: (pictures)
  typeName: List:CMPicture
```


### Struct

**Type Descriptor**: `!Struct`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the struct value from the source object.
  * **`typeName`**: The type name of the static object model that applies to the struct value.
  * **`nonNull`**: Optional constraint for the returned value.
  * **`directives`**: Optional list of directives to apply.

**Example**:

```yaml
- !Struct
  name: timeLine
  sourceName: (timeLine)
  typeName: TimeLine
```

A `Struct` is converted into a nested map and a static object type must be defined for accessing the map values.
See the `TimeLine` and `TimeLineEntry` types in the sample schema for the returned object types.


### URI Property

**Type Descriptor**: `!Uri`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the value from the source object.
  * **`typeName`**: For now must be set to `String`. 
  * **`nonNull`**: Optional constraint for the returned value.
  * **`directives`**: Optional list of directives to apply.

**Example**:

```yaml
- !Uri
  name: link
  sourceName: this
  typeName: String
```


### Setting

**Type Descriptor**: `!Setting`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Nested path within the merged local/linked settings of a content source. Path segments are separated by slash '/'.
  * **`typeName`**: The returned value's type.
  * **`defaultValue`**: An optinal default value if the setting isn't defined or `null`.

**Example**:

```yaml
  - !Setting
    name: price
    sourceName: /price
    typeName: Float
```


### Page Grid

**Type Descriptor**: `!PageGrid`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression to the content's grid property.
  * **`typeName`**: The type name of the static grid model. 
  * **`nonNull`**: Optional constraint for the returned value.

**Example**:

```yaml
- !PageGrid
  name: grid
  sourceName: placement
  typeName: PageGrid
```

See the `PageGrid` and `PageGridPlacement` types in the sample schema for the returned object types.


### Navigation

**Type Descriptor**: `!Navigation`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Name of the property to retrieve from the navigation model.
  * **`typeName`**: The returned value's interface/object type.
  * **`nonNull`**: Optional constraint for the returned value.

**Example**:

```yaml
- !Navigation
  name: children
  sourceName: children
  typeName: List:CMLinkable
```

The following properties can be retrieved from a content navigation model:

  * **`hidden`**: True if the content object should be hidden in the navigation tree.
  * **`hiddenInSitemap`**: `True` if the content object should be hidden in the sitemap.
  * **`context`**: The context of the content object, determined by a context strategy.
  * **`children`**: The children of the content object.
  * **`pathToRoot`**: The navigation path from the root to the content object.


### Bean

**Type Descriptor**: `!Bean`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: The Spring bean's name.
  * **`fallbackSources`**: Optional list of source names passed to the bean.
  * **`typeName`**: The returned value's type.
  * **`nonNull`**: Optional constraint for the returned value.

**Example**:

```yaml
- !Bean
  name: subject
  sourceName: subjectBean
  typeName: String
```

A bean field uses a generic data fetcher which delegates value retrieval to a named bean defined in the Spring context.

The bean must be a subclass of `DataFetcherDelegateBean`:

```java
package com.coremedia.caas.schema.datafetcher.delegate;

...

public interface DataFetcherDelegateBean {

  Object get(ContentProxy source, String sourceName, List<String> fallbackSourceNames, String typeName, DataFetchingEnvironment environment) throws Exception;
}
```


### Metadata

**Type Descriptor**: `!Meta`

**Properties**:

  * **`name`**: The field's name.
  * **`typeName`**: Matching type for the selected field.
  * **`nonNull`**: Optional constraint for the returned value.

A metadata field returns internal schema information. Valid field names are:

  * `__interfaces`: List of all the object's implemented interface types. Set `typeName` to `List:String`.
  * `__baseinterface`: The object's primary interface, e.g. `CMLinkable` for object type `CMLinkableImpl`. Set `typeName` to `String`.

**Example**:

```yaml
- !Meta
  name: __baseinterface
  typeName: String
  nonNull: true
```


## Types

### Scalars

All scalar types of the [graphql-java](https://github.com/graphql-java/graphql-java) library are supported:

  * `Boolean`
  * `BigDecimal`
  * `BigInteger`
  * `Byte`
  * `Char`
  * `Float`
  * `ID`
  * `Integer`
  * `Long`
  * `Short`
  * `String`


### Interface/Object Types

Interface types for content objects are named like their name in the document type model, e.g. `CMLinkable`.  
Object types append `Impl` to their interface name, e.g. `CMLinkableImpl`.


### Lists

List types are defined by using the base scalar or interface/object type prefixed with `List:`, e.g. `List:String`, `List:CMLinkable`.


## Type Conversion

Limited type conversion is performed on scalar types using the default Spring type converters.


## Path Expressions

Source specifications for content and bean properties are evaluated as path expressions.

  * `(name)`: Get property `name` from the UAPI content object.
  * `[index]`: Get indexed property at position `index` from a list or array.
  * `name`: Get value from bean getter `name`.
  * `exp1`.`exp2`: Execute expression 2 on the value of expression 1.
  
Example fetching the view type name from a CMLinkable:

```
(viewtype)[0].(layout)
```

### this

The special path expression `this` refers to the current object. It's used e.g. for generating links:
 
```yaml
- !Uri
  name: link
  sourceName: this
  typeName: String
```


## Directives

The schema supports the two directives `if` and `filter` which are the same as the ones applied to the [queries](Queries).
Directives in the schema always take precedence over directives defined in the queries.

**Example**:

```yaml
- !Struct
  name: timeLine
  sourceName: (timeLine)
  typeName: TimeLine
  directives:
    - !Directive
      name: if
      arguments:
        test: getLink('viewtype')?.getString('layout') == 'shoppable'
```
