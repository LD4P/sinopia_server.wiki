## Viewing Basics

If you have jq installed, I suggest piping to it (`| jq '.'`) for json formatting.  E.g. 

```bash
curl -H "Accept:application/ld+json" 'http://trellis.development.sinopia.io:8080' | jq '.'
```

vs

```bash
curl -H "Accept:application/ld+json" 'http://trellis.development.sinopia.io:8080'
```

### Top Level container:

```bash
curl -H "Accept:application/ld+json" 'http://trellis.development.sinopia.io:8080' | jq '.'
```

### ACL Permissions:

```bash
curl -H "Accept:application/ld+json" 'http://trellis.development.sinopia.io:8080/?ext=acl' | jq '.'
```


## If starting from scratch:

### Creating Group

Note Slug in Header:  `-H "Slug:sinopia` which creates a nice path

```bash
curl -i -X POST --data-binary @sinopia_server/dev-fixtures/sinopia-developers-group-container.jsonld -H 'Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"' -H "Content-Type:application/ld+json" -H "Slug:sinopia" http://trellis.development.sinopia.io:8080 -u ndushay:S3cr3t!
```

returns

```bash
HTTP/1.1 201 Created
Date: Thu, 07 Feb 2019 19:39:09 GMT
Content-Length: 0
Connection: keep-alive
Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
Link: <http://trellis.development.sinopia.io:8080/?ext=acl>; rel="acl"
Location: http://trellis.development.sinopia.io:8080/sinopia
```

### View Group container

```bash
curl -H "Accept:application/ld+json" 'http://trellis.development.sinopia.io:8080/sinopia' | jq '.'
```

returns

```JSONLD
{
  "@id": "http://trellis.development.sinopia.io:8080/sinopia",
  "rdfs:label": "Sinopia Developers Group",
  "@context": {
    "label": {
      "@id": "rdfs:label"
    },
    "schema": "http://schema.org/",
    "owl": "http://www.w3.org/2002/07/owl#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "memento": "http://mementoweb.org/ns#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "acl": "http://www.w3.org/ns/auth/acl#",
    "geo": "http://www.w3.org/2003/01/geo/wgs84_pos#",
    "dc11": "http://purl.org/dc/elements/1.1/",
    "as": "https://www.w3.org/ns/activitystreams#",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "ldp": "http://www.w3.org/ns/ldp#",
    "time": "http://www.w3.org/2006/time#",
    "prov": "http://www.w3.org/ns/prov#",
    "dc": "http://purl.org/dc/terms/"
  }
}

```

### Permissions for Group

## Writing Templates to Group