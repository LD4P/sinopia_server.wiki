See WIP Swagger specification here: https://github.com/LD4P/sinopia_server/blob/master/swagger.yaml

See resource models here: https://ld4p.github.io/sinopia/models

See `trellis-ext-db` setup instructions here: https://github.com/LD4P/sinopia_server/blob/master/README.md

_FYI: All mentions of Trellis below mean a running instance of `trellis-db` (the name of a release from [`trellis-ext-db`](https://github.com/trellis-ldp/trellis-ext-db))._

# Base Container

Upon spinning up an instance of Trellis, there is an automatically-created base container (LDP basic container) at http://localhost:8080/ (referenced as `trellis:data/` in the Postgres resources table).

## Get Base Container Resource Data

Note: this will not have any data upon first spin-up.

```
$ curl -i -H "Accept:application/ld+json" http://localhost:8080/
$ HTTP/1.1 200 OK
  Date: Fri, 02 Nov 2018 00:15:20 GMT
  Last-Modified: Fri, 02 Nov 2018 00:15:20 GMT
  Vary: Accept
  Vary: Prefer
  Vary: Accept-Datetime
  Content-Type: application/ld+json
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
  Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
  Link: <http://localhost:8080/>; rel="self"
  Link: <http://localhost:8080/>; rel="original timegate"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
  Accept-Patch: application/sparql-update
  Accept-Post: text/turtle,application/ld+json,application/n-triples
  Link-Template: <http://localhost:8080/{?version}>; rel="http://mementoweb.org/ns#Memento"
  Link-Template: <http://localhost:8080/{?subject,predicate,object}>; rel="http://www.w3.org/ns/ldp#RDFSource"
  ETag: W/"6a36bc54afc169649bdededb3e4e2f64"
  Allow: GET,HEAD,OPTIONS,PATCH,PUT,DELETE,POST
  Cache-Control: no-transform, must-revalidate, max-age=86400
  Vary: Accept-Encoding
  Content-Length: 3

  []
```

## Add Data on Base Container

Metadata to be put on the base container [`fixtures/base-container.jsonld`](../blob/master/fixtures/base-container.jsonld)

Command to add the above metadata to the base container:

```
$ curl -i -X PUT --data-binary @fixtures/base-container.jsonld -H "Content-Type:application/ld+json" http://localhost:8080/
$ HTTP/1.1 204 No Content
  Date: Fri, 02 Nov 2018 00:19:09 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
  Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
```

## View Default ACL (Permissions) on Base Container

```
$ curl -H "Accept:application/ld+json" 'http://localhost:8080/?ext=acl'
$ [
    {
      "@id": "http://localhost:8080/#auth",
      "http://www.w3.org/ns/auth/acl#mode": [
        {
          "@id": "http://www.w3.org/ns/auth/acl#Read"
        },
        {
          "@id": "http://www.w3.org/ns/auth/acl#Write"
        },
        {
          "@id": "http://www.w3.org/ns/auth/acl#Control"
        }
      ],
      "http://www.w3.org/ns/auth/acl#agentClass": [
        {
          "@id": "http://xmlns.com/foaf/0.1/Agent"
        }
      ],
      "http://www.w3.org/ns/auth/acl#accessTo": [
        {
          "@id": "http://localhost:8080/"
        }
      ]
    }
  ]
```

## Update ACL (Permissions) on Base Container

New ACL Permissions to apply to base container [`fixtures/new-base-acl.jsonld`](../blob/master/fixtures/new-base-acl.jsonld).

Command to update the ACL on the base container:

```
$ curl -i -X PUT --data-binary @fixtures/new-base-acl.jsonld -H "Content-Type:application/ld+json" 'http://localhost:8080/?ext=acl'
$ HTTP/1.1 204 No Content
  Date: Thu, 01 Nov 2018 18:25:43 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
  Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
```

Now get the data for the new base container ACL:

```
$ curl -H "Accept:application/ld+json" 'http://localhost:8080/?ext=acl'
$ [
    {
      "@id": "http://localhost:8080/#admin",
      "http://www.w3.org/ns/auth/acl#accessTo": [
        {
          "@id": "http://localhost:8080/"
        }
      ],
      "http://www.w3.org/ns/auth/acl#agent": [
        {
          "@id": "http://sinopia.io/users/cmharlow"
        }
      ],
      "http://www.w3.org/ns/auth/acl#mode": [
        {
          "@id": "http://www.w3.org/ns/auth/acl#Read"
        },
        {
          "@id": "http://www.w3.org/ns/auth/acl#Write"
        },
        {
          "@id": "http://www.w3.org/ns/auth/acl#Control"
        }
      ]
    },
    {
      "@id": "http://localhost:8080/#worldread",
      "http://www.w3.org/ns/auth/acl#accessTo": [
        {
          "@id": "http://localhost:8080/"
        }
      ],
      "http://www.w3.org/ns/auth/acl#agentClass": [
        {
          "@id": "http://xmlns.com/foaf/0.1/Agent"
        }
      ],
      "http://www.w3.org/ns/auth/acl#mode": [
        {
          "@id": "http://www.w3.org/ns/auth/acl#Read"
        }
      ]
    }
  ]
```

# Groups (Containers)

## Create Group Container (always within Base Container)

Metadata to be put on the base container [`fixtures/group_defs/pcc.jsonld`](../blob/master/fixtures/group_defs/pcc.jsonld).

Command to create a PCC Group (`ldp:BasicContainer`) with the above data:

```
$ curl -i -X POST --data-binary @fixtures/group_defs/pcc.jsonld -H 'Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"' -H "Content-Type:application/ld+json" -H "Slug:pcc" http://localhost:8080/ -u cmharlow:S3cr3t!
$ HTTP/1.1 201 Created
  Date: Thu, 01 Nov 2018 19:23:22 GMT
  Location: http://localhost:8080/pcc
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
  Content-Length: 0
```

_Note that the Header field for the BasicContainer link needs to be formatted **as so**, because if it cannot be understood, Trellis will default to an option that doesn't support POST operations against it (so the following commands won't work)._

There is also data for creating a Stanford Group, Cornell Group, and Columbia Group:

```
$ curl -i -X POST --data-binary @fixtures/group_defs/cornell.jsonld -H 'Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"' -H "Content-Type:application/ld+json" -H "Slug:cornell" http://localhost:8080/ -u cmharlow:S3cr3t!
$ HTTP/1.1 201 Created
  Date: Tue, 06 Nov 2018 23:53:39 GMT
  Location: http://localhost:8080/cornell
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
  Content-Length: 0
$ curl -i -X POST --data-binary @fixtures/group_defs/stanford.jsonld -H 'Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"' -H "Content-Type:application/ld+json" -H "Slug:stanford" http://localhost:8080/ -u cmharlow:S3cr3t!
$ HTTP/1.1 201 Created
  Date: Tue, 06 Nov 2018 23:54:16 GMT
  Location: http://localhost:8080/stanford
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
  Content-Length: 0
$ curl -i -X POST --data-binary @fixtures/group_defs/columbia.jsonld -H 'Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"' -H "Content-Type:application/ld+json" -H "Slug:columbia" http://localhost:8080/ -u cmharlow:S3cr3t!
$ HTTP/1.1 201 Created
  Date: Tue, 06 Nov 2018 23:54:32 GMT
  Location: http://localhost:8080/columbia
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
  Content-Length: 0
```

## Update Data on Group Container

Metadata to be updated on the base container [`fixtures/group_defs/pcc-updated.jsonld`](../blob/master/fixtures/group_defs/pcc-updated.jsonld).

Command to update data on the Group with the above data:

```
$ curl -i -X PUT --data-binary @fixtures/group_defs/pcc-updated.jsonld -H "Content-Type:application/ld+json" http://localhost:8080/pcc -u cmharlow:S3cr3t!
$ HTTP/1.1 204 No Content
  Date: Wed, 07 Nov 2018 00:05:31 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
  Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
  Link: <http://localhost:8080/pcc?ext=acl>; rel="acl"
```

Get a Memento historical version of that Group (look for previous version Memento URIs in the header of a GET response on `http://localhost:8080/pcc`):

```
$ curl -i 'http://localhost:8080/pcc?version=1541118689000'
$ HTTP/1.1 200 OK
  Date: Fri, 02 Nov 2018 00:36:50 GMT
  Last-Modified: Fri, 02 Nov 2018 00:31:29 GMT
  Vary: Accept
  Vary: Prefer
  Content-Type: text/turtle
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/pcc?version=1541118689000>; rel="self"
  Link: <http://localhost:8080/pcc>; rel="original timegate"
  Link: <http://localhost:8080/pcc?ext=timemap>; rel="timemap"; from="Thu, 1 Nov 2018 19:23:22 GMT"; until="Fri, 2 Nov 2018 00:36:50 GMT"; type="application/link-format"
  Link: <http://localhost:8080/pcc?version=1541100202000>; rel="memento"; datetime="Thu, 1 Nov 2018 19:23:22 GMT"
  Link: <http://localhost:8080/pcc?version=1541100409000>; rel="memento"; datetime="Thu, 1 Nov 2018 19:26:49 GMT"
  Link: <http://localhost:8080/pcc?version=1541118689000>; rel="memento"; datetime="Fri, 2 Nov 2018 00:31:29 GMT"
  Link: <http://localhost:8080/pcc?version=1541118940000>; rel="memento"; datetime="Fri, 2 Nov 2018 00:35:40 GMT"
  Link: <http://localhost:8080/pcc?ext=acl>; rel="acl"
  Memento-Datetime: Fri, 02 Nov 2018 00:31:29 GMT
  Link-Template: <http://localhost:8080/pcc{?version}>; rel="http://mementoweb.org/ns#Memento"
  Link-Template: <http://localhost:8080/pcc{?subject,predicate,object}>; rel="http://www.w3.org/ns/ldp#RDFSource"
  ETag: W/"1098778ce7bec412b3dabfca94d14aac"
  Allow: GET,HEAD,OPTIONS
  Cache-Control: no-transform, must-revalidate, max-age=86400
  Vary: Accept-Encoding
  Content-Length: 821

  @prefix schema:  <http://schema.org/> .
  @prefix owl:  <http://www.w3.org/2002/07/owl#> .
  @prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
  @prefix memento:  <http://mementoweb.org/ns#> .
  @prefix skos:  <http://www.w3.org/2004/02/skos/core#> .
  @prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
  @prefix acl:  <http://www.w3.org/ns/auth/acl#> .
  @prefix geo:  <http://www.w3.org/2003/01/geo/wgs84_pos#> .
  @prefix dc11:  <http://purl.org/dc/elements/1.1/> .
  @prefix as:  <https://www.w3.org/ns/activitystreams#> .
  @prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
  @prefix ldp:  <http://www.w3.org/ns/ldp#> .
  @prefix time:  <http://www.w3.org/2006/time#> .
  @prefix prov:  <http://www.w3.org/ns/prov#> .
  @prefix dc:  <http://purl.org/dc/terms/> .

  <http://localhost:8080/>
          rdfs:label  "PCC Group" .
```

## Delete Group Container

Note: this will block reusing that slug for any future Groups created!

```
$ curl -i -X DELETE http://localhost:8080/pcc -u cmharlow:S3cr3t!
$ HTTP/1.1 204 No Content
  Date: Thu, 01 Nov 2018 19:27:49 GMT
  Link: <http://localhost:8080/pcc?ext=acl>; rel="acl"
```

## Try Getting Deleted Group Container Data

```
$ curl -H "Accept:application/ld+json" http://localhost:8080/pcc
$ {
    "code": 410,
    "message": "HTTP 410 Gone"
  }
```

## Add WebACL Permissions to Groups

Without this, these groups will default to the ACL Permissions applied to the base container (see above). We want to create and apply Group-specific permissions. ACL data to be added on the Stanford Group container: [`fixtures/group_acl_defs/stanford-acl.jsonld`](../blob/master/fixtures/group_acl_defs/stanford-acl.jsonld). This will let a new user, `suntzu`, edit resources within Stanford (but not edit any other resources in other groups).

Command to add ACL permissions (above) on the Stanford Group:

```
$ curl -i -X PUT --data-binary @fixtures/group_acl_defs/stanford-acl.jsonld -H "Content-Type: application/ld+json" "http://localhost:8080/stanford?ext=acl" -u cmharlow:S3cr3t!
$ HTTP/1.1 100 Continue

  HTTP/1.1 204 No Content
  Date: Tue, 06 Nov 2018 23:58:20 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
```

# Resources (RDF Sources)

## Create Resource within Group
Metadata for a resource to be created within the Stanford group: [`fixtures/resource_defs/resource1.jsonld`](../blob/master/fixtures/resource_defs/resource1.jsonld)

Command to create the Resource with the above data in the Stanford group:

```
$ curl -i -X POST --data-binary @fixtures/resource_defs/resource1.jsonld -H 'Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"' -H "Content-Type: application/ld+json" http://localhost:8080/stanford -u 'suntzu:S6ntz6?'
$ HTTP/1.1 201 Created
  Date: Wed, 07 Nov 2018 00:07:01 GMT
  Location: http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/stanford?ext=acl>; rel="acl"
  Content-Length: 0
```

## Get Resource Data

The Trellis server, when provided JSON-LD for creating a new resource without a specified resource URI (or slug in the cURL command) will assign a UUID. Look for the resource URI minted in the `Location` key in the POST response header (see above as an example).

```
$ curl -i http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b
$ HTTP/1.1 200 OK
  Date: Wed, 07 Nov 2018 00:07:30 GMT
  Last-Modified: Wed, 07 Nov 2018 00:07:01 GMT
  Vary: Accept
  Vary: Prefer
  Vary: Accept-Datetime
  Content-Type: text/turtle
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b>; rel="self"
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b>; rel="original timegate"
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b?ext=timemap>; rel="timemap"; from="Wed, 7 Nov 2018 00:07:01 GMT"; until="Wed, 7 Nov 2018 00:07:30 GMT"; type="application/link-format"
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b?version=1541549221000>; rel="memento"; datetime="Wed, 7 Nov 2018 00:07:01 GMT"
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b?ext=acl>; rel="acl"
  Accept-Patch: application/sparql-update
  Link-Template: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b{?version}>; rel="http://mementoweb.org/ns#Memento"
  Link-Template: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b{?subject,predicate,object}>; rel="http://www.w3.org/ns/ldp#RDFSource"
  ETag: W/"46782aa276dfe5a35e788161a4a5fb12"
  Allow: GET,HEAD,OPTIONS,PATCH,PUT,DELETE
  Cache-Control: no-transform, must-revalidate, max-age=86400
  Vary: Accept-Encoding
  Content-Length: 982

  @prefix schema:  <http://schema.org/> .
  @prefix bf:  <http://id.loc.gov/ontologies/bibframe/> .
  @prefix owl:  <http://www.w3.org/2002/07/owl#> .
  @prefix wikiba:  <http://wikiba.se/ontology-beta#> .
  @prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
  @prefix memento:  <http://mementoweb.org/ns#> .
  @prefix skos:  <http://www.w3.org/2004/02/skos/core#> .
  @prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#> .
  @prefix acl:  <http://www.w3.org/ns/auth/acl#> .
  @prefix geo:  <http://www.w3.org/2003/01/geo/wgs84_pos#> .
  @prefix dc11:  <http://purl.org/dc/elements/1.1/> .
  @prefix as:  <https://www.w3.org/ns/activitystreams#> .
  @prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
  @prefix ldp:  <http://www.w3.org/ns/ldp#> .
  @prefix time:  <http://www.w3.org/2006/time#> .
  @prefix prov:  <http://www.w3.org/ns/prov#> .
  @prefix dc:  <http://purl.org/dc/terms/> .

  <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b>
          dc:title  "Sinopia Resource 1" .
```

## Update Resource Data

Metadata for a resource to be created within the Stanford group: [`fixtures/resource_defs/resource1-updated.jsonld`](../blob/master/fixtures/resource_defs/resource1-updated.jsonld)

Command to update the Resource with the above data in the Stanford group:

```
$ curl -i -X PUT --data-binary @fixtures/resource_defs/resource1-updated.jsonld -H "Content-Type: application/ld+json" http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b -u 'suntzu:S6ntz6?'
$ HTTP/1.1 204 No Content
  Date: Fri, 02 Nov 2018 22:49:04 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b?ext=acl>; rel="acl"
```

## Delete a Resource

You can also delete a resource. Notes: 1. you will not be able to reuse the provided identifier; 2. if you delete a Group, Trellis does not recurse through the membership to delete that as well.

```
$ curl -i -X DELETE http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b -u 'suntzu:S6ntz6?'                         0 < 16:09:14
$ HTTP/1.1 204 No Content
  Date: Wed, 07 Nov 2018 00:09:14 GMT
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b?ext=acl>; rel="acl"
$ curl -i http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b                                                       0 < 16:10:24
$ HTTP/1.1 410 Gone
  Date: Wed, 07 Nov 2018 00:10:29 GMT
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b?ext=timemap>; rel="timemap"; from="Wed, 7 Nov 2018 00:07:01 GMT"; until="Wed, 7 Nov 2018 00:10:29 GMT"; type="application/link-format"
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b?version=1541549221000>; rel="memento"; datetime="Wed, 7 Nov 2018 00:07:01 GMT"
  Link: <http://localhost:8080/stanford/6f9d9dd9-d802-4a41-b955-d8f96c6f7b6b?version=1541549285000>; rel="memento"; datetime="Wed, 7 Nov 2018 00:08:05 GMT"
  Content-Type: application/json
  Content-Length: 38

  {"code":410,"message":"HTTP 410 Gone"}
```

## Create Resource within Group with Provided ID
Metadata for a resource to be created within the Stanford group: [`fixtures/resource_defs/resource1.jsonld`](../blob/master/fixtures/resource_defs/resource1.jsonld)

Command to create the Resource with the above data in the Stanford group:

```
$ curl -i -X POST --data-binary @fixtures/resource_defs/resource1-updated.jsonld -H "Slug: resource1" -H 'Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"' -H "Content-Type: application/ld+json" http://localhost:8080/stanford -u 'suntzu:S6ntz6?'
$ HTTP/1.1 201 Created
  Date: Fri, 02 Nov 2018 23:22:44 GMT
  Location: http://localhost:8080/stanford/resource1
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/stanford?ext=acl>; rel="acl"
  Content-Length: 0
```

## Create a New Resource & Link to an Existing Resource

Metadata for a new resource to be created within the Stanford group and linked to the existing resource: [`fixtures/resource_defs/resource2.jsonld`](../blob/master/fixtures/resource_defs/resource2.jsonld)

Command to update the Resource with the above data in the Stanford group:

```
$ curl -i -X POST --data-binary @fixtures/resource_defs/resource2.jsonld -H 'Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"' -H "Slug: resource2" -H "Content-Type: application/ld+json" http://localhost:8080/stanford -u 'suntzu:S6ntz6?'
$ HTTP/1.1 201 Created
  Date: Fri, 02 Nov 2018 23:23:00 GMT
  Location: http://localhost:8080/stanford/resource2
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/stanford?ext=acl>; rel="acl"
  Content-Length: 0
```

# Profiles and Resource Templates (Non-RDF Sources)

## Create Profile within Group
Sample profile (JSON document) to be created within the Stanford group: [`fixtures/profile_defs/profile1.json`](../blob/master/fixtures/profile_defs/profile1.json)

Command to create the Profile in the Stanford group:

```
$ curl -i -X POST --data-binary @fixtures/profile_defs/profile1.json -H "Slug: profile1" -H 'Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"' -H "Content-Type: application/json" http://localhost:8080/stanford -u 'suntzu:S6ntz6?'
$ HTTP/1.1 100 Continue

  HTTP/1.1 201 Created
  Date: Fri, 02 Nov 2018 23:57:04 GMT
  Location: http://localhost:8080/stanford/profile1
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/stanford?ext=acl>; rel="acl"
  Content-Length: 0
```

## Get Profile Data

```
$ curl -i http://localhost:8080/stanford/profile1
$ HTTP/1.1 200 OK
  Date: Fri, 02 Nov 2018 23:59:02 GMT
  Last-Modified: Fri, 02 Nov 2018 23:57:04 GMT
  Vary: Accept
  Vary: Accept-Datetime
  Vary: Range
  Vary: Want-Digest
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/stanford/profile1>; rel="canonical"
  Link: <http://localhost:8080/stanford/profile1?ext=description>; rel="describedby"
  Link: <http://localhost:8080/stanford/profile1>; rel="self"
  Link: <http://localhost:8080/stanford/profile1>; rel="original timegate"
  Link: <http://localhost:8080/stanford/profile1?ext=timemap>; rel="timemap"; from="Fri, 2 Nov 2018 23:57:04 GMT"; until="Fri, 2 Nov 2018 23:59:02 GMT"; type="application/link-format"
  Link: <http://localhost:8080/stanford/profile1?version=1541203024000>; rel="memento"; datetime="Fri, 2 Nov 2018 23:57:04 GMT"
  Link: <http://localhost:8080/stanford/profile1?ext=acl>; rel="acl"
  Content-Type: application/json
  Link-Template: <http://localhost:8080/stanford/profile1{?version}>; rel="http://mementoweb.org/ns#Memento"
  Accept-Ranges: bytes
  ETag: "c664af52281923ff2f196bc1481052e0"
  Allow: GET,HEAD,OPTIONS,PUT,DELETE
  Cache-Control: no-transform, must-revalidate, max-age=86400
  Vary: Accept-Encoding
  Transfer-Encoding: chunked

  {
    "Profile": {
      "resourceTemplates": [
        {
          "propertyTemplates": [
  ...
```

## Update a Profile or Resource Template

Updated Profile: [`fixtures/profile_defs/profile1-updated.jsonld`](../blob/master/fixtures/profile_defs/profile1-updated.jsonld)

Command to update Profile 1 (replace the current with a new copy) in the Stanford group:

```
$ curl -i -X PUT --data-binary @fixtures/profile_defs/profile1-updated.json -H "Content-Type: application/json" http://localhost:8080/stanford/profile1 -u 'suntzu:S6ntz6?'
$ HTTP/1.1 100 Continue

  HTTP/1.1 204 No Content
  Date: Sat, 03 Nov 2018 00:02:50 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/stanford/profile1?ext=acl>; rel="acl"
```

## Create a New Group, Add Two Profiles, and Assign Group-level & Profile-level permissions

These are some commands coupled, in case for Profiles we decide to not use the Groups for permissions, and instead want profile-specific permissions.

_NB: Without specifically adding an ACL document on the Profiles container, it inherits permissions from the Base Container._

```
$ curl -i -X POST --data-binary @fixtures/group_defs/profiles.jsonld -H 'Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"' -H "Content-Type:application/ld+json" -H "Slug:profiles" http://localhost:8080/ -u cmharlow:S3cr3t!
$ HTTP/1.1 201 Created
  Date: Sat, 03 Nov 2018 00:08:44 GMT
  Location: http://localhost:8080/profiles
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
  Content-Length: 0
$ curl -i -X POST --data-binary @fixtures/profile_defs/profile1.json -H "Slug: Monograph" -H 'Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"' -H "Content-Type: application/json" http://localhost:8080/profiles -u cmharlow:S3cr3t!
$ HTTP/1.1 100 Continue

  HTTP/1.1 201 Created
  Date: Sat, 03 Nov 2018 00:13:41 GMT
  Location: http://localhost:8080/profiles/Monograph
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/profiles?ext=acl>; rel="acl"
  Content-Length: 0
$ curl -i -X POST --data-binary @fixtures/profile_defs/profile2.json -H "Slug: NotatedMusic" -H 'Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"' -H "Content-Type: application/json" http://localhost:8080/profiles -u cmharlow:S3cr3t!
$ HTTP/1.1 100 Continue

  HTTP/1.1 201 Created
  Date: Sat, 03 Nov 2018 00:16:24 GMT
  Location: http://localhost:8080/profiles/NotatedMusic
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/profiles?ext=acl>; rel="acl"
  Content-Length: 0
```

You can retrieve these Profiles with a HTTP GET (the payload / body of the response is the JSON profile), and it also has the same Memento versions support and ACL permissions support as with RDF Resources above:

```
$ curl -i --head http://localhost:8080/profiles/Monograph                                                                           0 < 16:14:42
$ HTTP/1.1 200 OK
  Date: Wed, 07 Nov 2018 00:14:50 GMT
  Last-Modified: Wed, 07 Nov 2018 00:14:10 GMT
  Vary: Accept
  Vary: Accept-Datetime
  Vary: Range
  Vary: Want-Digest
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/profiles/Monograph>; rel="canonical"
  Link: <http://localhost:8080/profiles/Monograph?ext=description>; rel="describedby"
  Link: <http://localhost:8080/profiles/Monograph>; rel="self"
  Link: <http://localhost:8080/profiles/Monograph>; rel="original timegate"
  Link: <http://localhost:8080/profiles/Monograph?ext=timemap>; rel="timemap"; from="Wed, 7 Nov 2018 00:14:10 GMT"; until="Wed, 7 Nov 2018 00:14:50 GMT"; type="application/link-format"
  Link: <http://localhost:8080/profiles/Monograph?version=1541549650000>; rel="memento"; datetime="Wed, 7 Nov 2018 00:14:10 GMT"
  Link: <http://localhost:8080/profiles/Monograph?ext=acl>; rel="acl"
  Content-Type: application/json
  Link-Template: <http://localhost:8080/profiles/Monograph{?version}>; rel="http://mementoweb.org/ns#Memento"
  Accept-Ranges: bytes
  ETag: "1582d8a8dc695a9e275d835689b5930d"
  Allow: GET,HEAD,OPTIONS,PUT,DELETE
  Content-Length: 0
```

Now let's assign two sets of permissions: a default Profiles container permissions that lets 3 users edit profiles within and add profiles to the Profiles container, and another that only lets 1 user edit a specific profile within the Profiles container.

Default Profile Container Permissions Document: [`fixtures/group_acl_defs/profiles-acl.jsonld`](../blob/master/fixtures/group_acl_defs/profiles-acl.jsonld)

Command to add a default permissions document on the Profiles container:

```
$ curl -i -X PUT --data-binary @fixtures/group_acl_defs/profiles-acl.jsonld -H "Content-Type: application/ld+json" "http://localhost:8080/profiles?ext=acl" -u cmharlow:S3cr3t!
$ HTTP/1.1 100 Continue

  HTTP/1.1 204 No Content
  Date: Wed, 07 Nov 2018 00:22:52 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
  Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
```

Specific Profile Permissions Document: [`fixtures/monograph-profile-acl.jsonld`](../blob/master/fixtures/monograph-profile-acl.jsonld)

Command to add a user-specific permissions document on a specific Profile (namely, `profiles:Monograph`):

```
$ curl -i -X PUT --data-binary @fixtures/monograph-profile-acl.jsonld -H "Content-Type: application/ld+json" "http://localhost:8080/profiles/Monograph?ext=acl" -u cmharlow:S3cr3t!
$ HTTP/1.1 204 No Content
  Date: Wed, 07 Nov 2018 00:38:49 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
```

Now if someone other than user `suntzu` tries to update the Monograph profile, it will throw an error:

```
$ curl -i -X PUT --data-binary @fixtures/profile_defs/profile1-updated.json -H "Content-Type: application/json" http://localhost:8080/profiles/Monograph
$ HTTP/1.1 100 Continue

  HTTP/1.1 401 Unauthorized
  Date: Wed, 07 Nov 2018 00:53:35 GMT
  WWW-Authenticate: Basic realm="trellis"
  Content-Type: application/json
  Content-Length: 46

  {"code":401,"message":"HTTP 401 Unauthorized"}
$ curl -i -X PUT --data-binary @fixtures/profile_defs/profile1-updated.json -H "Content-Type: application/json" http://localhost:8080/profiles/Monograph -u cmharlow:S3cr3t!
$ HTTP/1.1 100 Continue

  HTTP/1.1 403 Forbidden
  Date: Wed, 07 Nov 2018 00:56:15 GMT
  Content-Type: application/json
  Content-Length: 43

  {"code":403,"message":"HTTP 403 Forbidden"}
$ curl -i -X PUT --data-binary @fixtures/profile_defs/profile1-updated.json -H "Content-Type: application/json" http://localhost:8080/profiles/Monograph -u 'suntzu:S6ntz6?'
$ HTTP/1.1 100 Continue

  HTTP/1.1 204 No Content
  Date: Wed, 07 Nov 2018 00:56:51 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/profiles/Monograph?ext=acl>; rel="acl"
```

But both users can edit other profiles in the container that do not have profile-specific permissions:

```
$ curl -i -X PUT --data-binary @fixtures/profile_defs/profile2-updated.json -H "Content-Type: application/json" http://localhost:8080/profiles/NotatedMusic -u cmharlow:S3cr3t!
$  HTTP/1.1 100 Continue

  HTTP/1.1 204 No Content
  Date: Wed, 07 Nov 2018 00:57:26 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/profiles/NotatedMusic?ext=acl>; rel="acl"
$ curl -i -X PUT --data-binary @fixtures/profile_defs/profile2-updated.json -H "Content-Type: application/json" http://localhost:8080/profiles/NotatedMusic -u 'suntzu:S6ntz6?'
$ HTTP/1.1 100 Continue

  HTTP/1.1 204 No Content
  Date: Wed, 07 Nov 2018 00:57:36 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#NonRDFSource>; rel="type"
  Link: <http://localhost:8080/profiles/NotatedMusic?ext=acl>; rel="acl"
```

# Rough Notes on WIP LDP & Overall Server Specifications

**Overall**

* HTTP/1.1 conformant server
* Manages groups, JSON-LD resources, and administrative metadata
* Uses entity tags as response ETag header values, for responses that contain resource representations or successful responses to HTTP HEAD requests.
* Advertise minimal LDP support by a HTTP Link header with a target URI of http://www.w3.org/ns/ldp#Resource, and a link rel="type".
* Assigns default base-URI for relative-URI resolution to be the HTTP Request-URI when the resource already exists, and to the URI of the created resource when the request results in the creation of a new resource.
* Publishes constraints on clients’ ability to create or update resources, by adding a Link header with an appropriate context URI, a link relation of http://www.w3.org/ns/ldp#constrainedBy, and a target URI identifying a set of constraints, to all responses to requests that fail due to violation of those constraints.

**Sinopia Server RDF Expectations**

* `sinopia:Entity rdf:type ldp:Resource .` can be inferred by clients.
* Each Sinopia Entity described in RDF may also have `sinopia:Entity rdf:type ldp:RDFSource .`
* Each Sinopia RDF Entity should have at least one `rdf:type` set explicitly, and clients must assume that any Sinopia RDF Entity can have multiple `rdf:type` assertions that can change over time.
* Sinopia administrative metadata (server-generated) should use standard vocabularies like Dublin Core [DC-TERMS], RDF [rdf11-concepts] and RDF Schema [rdf-schema], whenever possible.
* Sinopia Server must not require clients to implement inferencing in order to recognize the subset of content defined.
* Clients must preserve all triples retrieved from a Sinopia RDF Entity using `HTTP GET` that it doesn’t change whether it understands the data or not, when its intent is to perform an update using `HTTP PUT`. The use of `HTTP PATCH` can avoid this burden for clients.

#### POST (Create resource in Provided Group URI)

* LDP servers should use the Content-Type request header to determine the request representation's format when the request has an entity body.
* LDP servers creating a LDP-RS via POST must interpret the null relative URI for the subject of triples in the LDP-RS representation in the request entity body as identifying the entity in the request body. Commonly, that entity is the model for the "to be created" LDPR, so triples whose subject is the null relative URI result in triples in the created resource whose subject is the created resource.
* LDP servers should assign the URI for the resource to be created using server application specific rules in the absence of a client hint.
* LDP servers may allow clients to suggest the URI for a resource created through POST, using the HTTP Slug header as defined in [RFC5023]. LDP adds no new requirements to this usage, so its presence functions as a client hint to the server providing a desired string to be incorporated into the server's final choice of resource URI.
* LDP servers that allow member creation via POST should not re-use URIs.
* Upon successful creation of an LDP-NR (HTTP status code of 201-Created and URI indicated by Location response header), LDP servers may create an associated LDP-RS to contain data about the newly created LDP-NR. If a LDP server creates this associated LDP-RS, it must indicate its location in the response by adding a HTTP Link header with a context URI identifying the newly created LDP-NR (instead of the effective request URI), a link relation value of describedby, and a target URI identifying the associated LDP-RS resource [RFC5988].
* LDP servers that support POST must include an Accept-Post response header on HTTP OPTIONS responses, listing POST request media type(s) supported by the server. LDP only specifies the use of POST for the purpose of creating new resources, but a server can accept POST requests with other semantics. While "POST to create" is a common interaction pattern, LDP clients are not guaranteed, even when making requests to a LDP server, that every successful POST request will result in the creation of a new resource; they must rely on out of band information for knowledge of which POST requests, if any, will have the "create new resource" semantics. This requirement on LDP servers is intentionally stronger than the one levied in the header registration; it is unrealistic to expect all existing resources that support POST to suddenly return a new header or for all new specifications constraining POST to be aware of its existence and require it, but it is a reasonable requirement for new specifications such as LDP.
* LDP servers that allow creation of LDP-RSs via POST must allow clients to create new members by enclosing a request entity body with a Content-Type request header whose value is application/ld+json [JSON-LD].

#### PUT (Create or Modify Provided URI)
* 4.2.4.6 LDP servers may choose to allow the creation of new resources using HTTP PUT.

* Replace the entire persistent state of the identified resource with the entity representation in the body of the request. LDP servers may ignore LDP-server-managed properties, and may ignore other properties such as dcterms:modified and dcterms:creator if they are handled specially by the server (for example, if the server overrides the value or supplies a default value). Any LDP servers that wish to support a more sophisticated merge of data provided by the client with existing state stored on the server for a resource must use HTTP PATCH, not HTTP PUT.
* Allow clients to update resources without requiring detailed knowledge of server-specific constraints.
* If an otherwise valid HTTP PUT request is received that attempts to change properties the server does not allow clients to modify, LDP servers must fail the request by responding with a 4xx range status code (typically 409 Conflict). LDP servers should provide a corresponding response body containing information about which properties could not be persisted.
* If an otherwise valid HTTP PUT request is received that contains properties the server chooses not to persist, e.g. unknown content, LDP servers must respond with an appropriate 4xx range status code. LDP servers should provide a corresponding response body containing information about which properties could not be persisted.
* Clients should use the HTTP If-Match header and HTTP ETags to ensure it isn’t modifying a resource that has changed since the client last retrieved its representation. LDP servers should require the HTTP If-Match header and HTTP ETags to detect collisions. LDP servers must respond with status code 412 (Condition Failed) if ETags fail to match when there are no other errors with the request [RFC7232]. LDP servers that require conditional requests must respond with status code 428 (Precondition Required) when the absence of a precondition is the only reason for rejecting the request [RFC6585].
* LDP servers should not allow HTTP PUT to update a LDPC’s containment triples; if the server receives such a request, it should respond with a 409 (Conflict) status code.
* LDP servers that allow LDPR creation via PUT should not re-use URIs.
* When a contained LDPR is deleted, the LDPC server must also remove the corresponding containment triple, which has the effect of removing the deleted LDPR from the containing LDPC.
* When a contained LDPR is deleted, and the LDPC server created an associated LDP-RS (see the LDPC POST section), the LDPC server must also delete the associated LDP-RS it created.

#### PATCH (partial update)

* LDP servers are recommended to support HTTP PATCH as the preferred method for updating a LDPC's minimal-container triples.

#### OPTIONS

* Support HTTP response headers for HTTP OPTIONS for the HTTP GET method.
* must include an Accept-Patch HTTP response header on HTTP OPTIONS requests, listing patch document media type(s) supported by the server.
* When responding to requests whose request-URI is a LDP-NR with an associated LDP-RS, a LDPC server must provide the same HTTP Link response header as is required in the create response.
