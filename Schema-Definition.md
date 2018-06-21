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


### Bean Property

**Type Descriptor**: `!Property`

**Properties**:

  * **`name`**: The fields's name.
  * **`sourceName`**: Optional path expression for the retrieving the value from the source object. The field's name is used if this property is not set.
  * **`typeName`**: The returned value's type.
  * **`nonNull`**: Optional constraint for the returned value.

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
  * **`typeName`**: The returned value's type.
  * **`nonNull`**: Optional constraint for the returned value.

**Example**:

```yaml
- !ContentProperty
  name: title
  sourceName: (title)
  typeName: String
```


### Richtext

**Type Descriptor**: `!Richtext`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the value from the source object.
  * **`typeName`**: For now must be set to `String`. 
  * **`nonNull`**: Optional constraint for the returned value.

**Example**:

```yaml
- !Richtext
  name: detailText
  sourceName: (detailText)
  typeName: String
```

See [Richtext](Richtext) for processing CoreMedia richtext properties. 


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


### URI Property

**Type Descriptor**: `!Uri`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the value from the source object.
  * **`typeName`**: For now must be set to `String`. 
  * **`nonNull`**: Optional constraint for the returned value.

**Example**:

```yaml
- !Uri
  name: link
  sourceName: this
  typeName: String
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


### Link

**Type Descriptor**: `!Link`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for retrieving the link list property value from the source object. The first element (if any) from the list ist returned.
  * **`typeName`**: The returned value's interface/object type.
  * **`nonNull`**: Optional constraint for the returned value.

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
  * **`typeName`**: The returned value's list type (the interface/object type prefixed with `List:`).
  * **`nonNull`**: Optional constraint for the returned value.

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

**Example**:

```yaml
- !Struct
  name: timeLine
  sourceName: (timeLine)
  typeName: TimeLine
```

A `Struct` is converted into a nested map and a static object type must be defined for accessing the map values.
See the `TimeLine` and `TimeLineEntry` types in the sample schema for the returned object types.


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
