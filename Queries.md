# Queries

Each [*Processing Definition*](Processing%20Definitions.md) defines a set of queries that can be executed on the CoreMedia content objects.  
See [*Introduction to GraphQL*](http://graphql.org/learn/) on how to write your own queries.

Each query must start with a special comment which defines the name, view name and root object type of the query. From this description the GraphQL query type is automatically generated.

```
#!query name=article view=default type=CMArticleImpl

query ArticleQuery {
  ...
}
```