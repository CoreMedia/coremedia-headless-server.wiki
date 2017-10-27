# Schema Generator

Use the *Schema Generator* application to create CaaS schema definition files from an existing document type model.


## Configuration

The generator configuration consists of the following files and directories:
  * **`schema.yml`**: Defines the content types to include in the schema.
  * **`customizers`**: Contains customizations to generated interface and object types. These can include additional or redefined fields or properties to ignore.
  * **`static`**: Custom schema definition files added to the generated schema, e.g. for beans returned by services like the page grid

See the following listing from the sample configuration:

```
.
├── schema.yml
├── customizers
|   ├── Content_.yml
|   └── CMLinkable.yml
|   └── ...
├── static
|   ├── PageGrid.yml
|   └── PageGridPlacement.yml
```

For each CoreMedia document type an interface and an object type definition are generated.  
The interface type contains the fields while the object type usually is empty.
The interface type name corresponds to the CoreMedia type name, the object type name appends the suffix `Impl` to the type name.


### schema.yml

This file contains a list of content types to include in the generated schema files.

```yaml
includedTypes:
  - Content_
  - CMArticle
  - CMCollection
  - ...
```


### Customizers

A customizer YAML file allows you to modify the generated output for an interface or object definition: It defines the following properties:
 
  * **`name`**: The mandatory name of the customized interface or object type
  * **`excludedProperties`**: The names of content properties to exclude from the generated type's field list. 
  * **`customFields`**: List of additional customized fields.
  

Example from the sample schema:

```yaml
name: CMImage
excludedProperties:
  - data
customFields:
  - !CustomField
    name: link
    sourceName: this
    targetType: String
    dataFetcher: Uri
```

#### Custom Fields

**Type Descriptor**: `!CustomField`

**Properties**:
  * **`name`**: The name of the added or modified field.
  * **`targetType`**: The type name of the returned value.
  * **`sourceName`**: A property/method name or a property path expression for retreiving the value.
  * **`dataFetcher`**: The data fetcher/field class name.
  * **`nonNull`**: Optional constraint for the returned value.

See [*Schema Definition*](Schema%20Definition.md) for additional information on fields.


### Static files

The files are added as is to the generated schema files. See [*Schema Definition*](Schema%20Definition.md) for the required syntax.
