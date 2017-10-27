# Processing Definitions

A *Processing Definition* wraps a specific configuration of the service. It consists of

 * A CaaS schema definition for the CoreMedia document type model either handcrafted or as input configuration for the [*Schema Generator*](Schema%20Generator.md).
   The schema definition is translated to a GraphQL schema by the Spring-Boot application.
 * A set of GraphQL queries executed on the defined schema and backed by the UAPI content objects and services (see [*Queries*](Queries.md)).
 * A mapping for the provided [*Link Builders*](Link%20Building.md).
 * A configuration for transforming CoreMedia Richtext (see [*Richtext*](Richtext.md)).

*Processing Definition* layout with schema:

```
.
├── link
|   └── link.yml
├── query
|   ├── article.graphql
|   ├── navigation.graphql
|   └── ...
├── richtext
|   ├── include
|   |   └── ...
|   ├── detail.yml
|   ├── teaser.yml
|   └── ...
└── schema
    ├── CMArticle.yml
    ├── CMArticleImpl.yml
    └── ...
```

*Processing Definition* layout with configuration for the [*Schema Generator*](Schema%20Generator.md):

```
.
├── config
|   ├── types
|   |   ├── customizers
|   |   |   └── ...
|   |   └── static
|   |       └── ...
|   └── schema.yml
├── link
|   └── link.yml
├── query
|   ├── article.graphql
|   ├── navigation.graphql
|   └── ...
└── richtext
    ├── include
    |   └── ...
    ├── detail.yml
    ├── teaser.yml
    └── ...
```


## Static Configuration

A static configuration is added to the Spring-Boot application at build time and loaded upon application start from the classpath.

Add the Maven dependency plugin to the pom.xml of the headless-serve-app module and configure the *Processing Definitions* to be added to the application.
See the following example for adding the supplied sample definition. 

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-dependency-plugin</artifactId>
  <executions>
    <execution>
      <id>unpack</id>
      <phase>compile</phase>
      <goals>
        <goal>unpack</goal>
      </goals>
      <configuration>
        <artifactItems>
          <artifactItem>
            <groupId>${project.groupId}</groupId>
            <artifactId>headless-pd-sample</artifactId>
            <version>${project.version}</version>
            <type>jar</type>
            <overWrite>true</overWrite>
            <excludes>META-INF/**</excludes>
            <outputDirectory>${project.build.directory}/classes/pd/sample</outputDirectory>
          </artifactItem>
        </artifactItems>
      </configuration>
    </execution>
  </executions>
</plugin>
```

Add the configuration to the Spring `staticProcessingDefinitions` bean in `com.coremedia.caas.StaticProcessingDefinitionConfig`:

```java
@Bean
@Qualifier("staticProcessingDefinitions")
public Map<String, CaasProcessingDefinition> loadStaticDefinitions(ContentRepository contentRepository, ApplicationContext applicationContext) throws IOException, InvalidTypeDefinition {
  ClasspathConfigResourceLoader sampleResourceLoader = new ClasspathConfigResourceLoader("pd/sample/");
  return ImmutableMap.of(
          "default", new CaasProcessingDefinitionLoader("default", sampleResourceLoader, contentRepository, applicationContext).load(),
          "fallback", minimalProcessingDefinition
  );
}
```


## Dynamic Configuration

*Processing Definitions* can be deployed (and changed) at runtime by uploading the built JAR file to the content repository.

Use a document type with a blob property named `data`, e.g. CMDownload if you don't have a custom type for resources, create a new document of that type, upload the JAR and link the document to the `localSettings` of a site.

![site configuration](img/pd_settings_config.png "Dynamic Configuration")

Multiple definitions can be uploaded per site, so the service can be customized per client application.
