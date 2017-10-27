# Schema Definition

The GraphQL schemas used by CaaS are created from YAML definition files.
Each file describes a GraphQL interface or object type with its inheritance and fields.
It is best practice to define an interface and object type for each used CoreMedia content type and only define fields within the interface type (this is automatically done when using the [*Schema Generator*](Schema%20Generator.md)).
 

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
  - !Property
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

**Type Descriptor**: `!Builtin`

**Properties**:

  * **`name`**: The fields's name.
  * **`sourceName`**: Optional path expression for the retrieving the value from the source object. The field's name is used if this property is not set.
  * **`typeName`**: The returned value's type.
  * **`nonNull`**: Optional constraint for the returned value.

**Example**:

```yaml
- !Builtin
  name: _name
  sourceName: name
  typeName: String
  nonNull: true
```


### Content Property

**Type Descriptor**: `!Property`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the value from the source object.
  * **`typeName`**: The returned value's type.
  * **`nonNull`**: Optional constraint for the returned value.

**Example**:

```yaml
- !Property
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

See [Richtext](Richtext.md) for processing CoreMedia richtext properties. 


### Settings

**Type Descriptor**: `!Settings`

**Properties**:

  * **`name`**: Set to `settings`.

**Example**:

```yaml
- !Settings
  name: settings
```

The settings field enables limited access to the local settings struct. It isn't directly accessible as an field, instead
it adds the following 4 field for flat typed access:

  * `booleanSetting(key, default)`
  * `integerSetting(key, default)`
  * `linkSetting(key)`
  * `stringSetting(key, default)`

The return type of a link setting is currently fixed to `CMObject`.
  
Use aliases in your GraphQL queries to access the settings:

```
cmsNavigationEnabled: booleanSetting(key: "cms.navigation.enabled", default: false)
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

**Example**:

```yaml
- !PageGrid
  name: grid
  sourceName: (placement)
```

See the `PageGrid` and `PageGridPlacement`types in the sample schema for the returned object types.


### Link

**Type Descriptor**: `!Link`

**Properties**:

  * **`name`**: The field's name.
  * **`sourceName`**: Path expression for the retrieving the link list property value from the source object. The first element (if any) from the list ist returned.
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


### Context

**Type Descriptor**: `!Context`

**Properties**:

  * **`name`**: The field's name.
  * **`typeName`**: The interface type of the document model base context objects, e.g. `CMNavigation`.

Returns an object's context as determined by the `ContextStrategy`.

**Example**:

```yaml
- !Context
  name: context
  typeName: CMNavigation
```


### Navigation Path

**Type Descriptor**: `!NavigationPath`

**Properties**:

  * **`name`**: The field's name.
  * **`typeName`**: The list interface type of the document model base navigation objects, e.g. `List:CMNavigation`.

Returns an object's navigation path from the site's root navigation node as determined by the `ContextStrategy` and `TreeRelation`.

**Example**:

```yaml
- !NavigationPath
  name: navigationPath
  typeName: List:CMNavigation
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
 
```
- !Uri
  name: link
  sourceName: this
  typeName: String
```
