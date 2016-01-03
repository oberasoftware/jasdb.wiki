JasDB comes with a REST webservice which allows retrieval of all the data stored in JasDB. By default, the REST webservice runs on port 7050. This can be changed in the jasdb.xml configuration file.

## Webservice operations
The Rest webservice has a number of operations that are available on the different data types.

### Retrieving Bags

In order to retrieve the bags for the default instance, a REST GET operation can be done:
```GET http://localhost:7050/Bags```

This results in the following response

```
{ "bags":[ 
  { 
    "instanceId":"default", 
    "name":"wikidata", 
    "size":268933, 
    "diskSize":85271236 
  } 
]}
```

The above result shows a single bag returned inside a json array. It displays some basic details about the bag like the diskSize in bytes and size (number of stored entities).

### Retrieving Entities

In order to retrieve the bags for the default instance a REST GET operation can be done:

```GET http://localhost:7050/Bags(wikidata)/Entities?top=2```

This will retrieve the entities for a bag with name ‘wikidata’ and will only retrieve the first 2 results.  Below, you can see some trimmed output

```
{ 
  size: 2, 
  timeMilliseconds: 0, 
  entities: [ { 
    documentId: "947162b3-2c55-4263-9ec3-d83311297aa1", 
    properties: [ { 
      __ID: "947162b3-2c55-4263-9ec3-d83311297aa1" 
    }, { 
      comment: "Robot: gewijzigd: [[ur:]]" 
    }, { 
      title: "Antropologie" 
    } 
  ] }, { 
    documentId: "0a7fecdd-fe88-42b3-b8f5-e81e0a4953c8", 
    properties: [ { 
      __ID: "0a7fecdd-fe88-42b3-b8f5-e81e0a4953c8" 
    }, { 
      title: "Afghanistan" 
    } 
  ] }
] }
```

### Querying entities

The JasDB Rest webservice has a multitude of query options through the rest webservice. The entities can be filtered using the following query syntax:

**Equals field / Value query**

```
/Bags(wikidata)/Entities(myfield=myvalue)
```

**AND Operation (,)**

```
/Bags(wikidata)/Entities(field1=val,field2=val)
```

**OR Operation (|)**

```
/Bags(wikidata)/Entities(field1=val1 | field1=val2)
```

**NOT Equals Operation**

```
/Bags(wikidata)/Entities(field1!=val1)
```

### Creating Bags

To create a bag with name ‘wikidata’ the following curl command can be used:

```
curl -H "Content-Type: application/json" 
-X POST "http://localhost:7050/Bags" -d '{"instanceId":"default","name":"wikidata"}'
```

### Creating entities

In order to create new entities using the REST webservice, a simple HTTP POST within the body of a valid JSON document will suffice.

```
POST http://localhost:7050/Bags(wikidata)/Entities
```

The following json document for example can be posted:

```
curl -H "Content-Type: application/json" -X POST http://localhost:7050/Bags\(wikidata\)/Entities -d 
'{   
"comment": "My Comment when adding wiki data", 
"contributorid": "174285", 
"contributorip": "null", 
"id": "34", 
"minor": "true", 
"revisionid": "29705046", 
"revisiontimestamp": "2012-02-28T03:06:56Z", 
"title": "Annie Cannon" 
}'
```