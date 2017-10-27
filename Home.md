# Getting started with CoreMedia Content as a Service (CaaS)

This guide will get you started in using the CoreMedia Content as a Service (CaaS) experience.

## Overview

CoreMedia CaaS is the framework which allows you to access your CoreMedia content through JSON responses. 

## Steps

### Step 1: Create processing definitions
[*Processing Definitions*](Processing%20Definitions.md) configure the response for specific types of content.

The first step in making a Processing Definition is to define a *schema*, which is a map from the content properties in the repository scheme to the attributes that you would like to extract.
These can be defined statically following the [*Schema Definition*](Schema%20Definition.md) or can be generated automatically using the [*Schema Generator*](Schema%20Generator.md). 

Then you define a set of [*Queries*](Queries.md) via GraphQL which will be matched against the *schema*. 
These queries will form the requests that you will use on the client-side to extract the content from the repository. 
The responses to these queries will be in the JSON format defined by the schema. 

There are two types of content properties which require special attention: links and richtext. 

For links there is an abstract *LinkBuilder* provided and implementing this interface allows you to extend the default link scheme. 
TODO: example or common use case

Richtext in CoreMedia has a complicated structure and the richtext markup must be transformed to plain string form in order to be delivered as usable JSON. 
A generic [*Richtext Transformation API*](Richtext.md) has been defined for this which may be used or extended as needed. 


### Step 2: Start the headless server

Once your processing definitions have been created, you can build the server and start it, either by Spring Boot or as a Tomcat webapp. 
See the headless server [*README*](../README.md) for details. 


### Step 3: Write the frontend client 

Use your favorite javascript framework to connect to the headless server and write templates to render CoreMedia content.
For details, see the *headless react client example*.

