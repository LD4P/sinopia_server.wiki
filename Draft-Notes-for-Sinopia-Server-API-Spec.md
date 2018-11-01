WIP Swagger version: https://github.com/LD4P/sinopia_server/blob/master/swagger.yaml

See resource models here: https://ld4p.github.io/sinopia/models

_FYI: All mentions of Trellis below mean a running instance of `trellis-db` (the name of a release from [`trellis-ext-db`](https://github.com/trellis-ldp/trellis-ext-db))._

# Base Container

Upon spinning up an instance of Trellis, there is an automatically created base container (LDP basic container) at http://localhost:8080/.

## Get Base Container Resource Data

Note: this will not have any data upon first spin-up.

```
$ curl -i -H "Accept:application/ld+json" -H "include:'http://www.trellisldp.org/ns/trellis#PreferAudit'" http://localhost:8080/
$ []
```

## Add Data on Base Container

Metadata to be put on the base container (`base-container.jsonld`):

```
{
  "@context": {
    "dcterms": "http://purl.org/dc/terms/",
    "ldp": "http://www.w3.org/ns/ldp#" },
  "@id": "http://localhost:8080/",
  "@type": ["ldp:Container", "ldp:BasicContainer"],
  "dcterms:title": "Sinopia LDP Server"
}
```


Command to add the above metadata:

```
$ curl -i -X PUT --data-binary @base-container.jsonld -H "Content-Type:application/ld+json" http://localhost:8080/
$ HTTP/1.1 204 No Content
  Date: Thu, 01 Nov 2018 18:11:05 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#Container>; rel="type"
  Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
```

## View Default ACL (Permissions) on Base Container

```
$ curl -H "Accept:application/ld+json" -H "include:'http://www.trellisldp.org/ns/trellis#PreferAudit'" 'http://localhost:8080/?ext=acl'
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

New ACL Permissions to apply to base container (`new-base-acl.jsonld`):

```
[
  {
    "@id": "http://localhost:8080/#auth",
    "http://www.w3.org/ns/auth/acl#mode": [
      {
        "@id": "http://www.w3.org/ns/auth/acl#Read"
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
  },
  {
    "@id": "http://localhost:8080/#auth1",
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
    "http://www.w3.org/ns/auth/acl#agent": [
      {
        "@id": "http://sinopia.io/users/cmharlow"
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

Command to update the ACL on the base container:

```
$ curl -i -X PUT --data-binary @new-base-acl.jsonld -H "Content-Type:application/ld+json" 'http://localhost:8080/?ext=acl'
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
$ curl -H "Accept:application/ld+json" -H "include:'http://www.trellisldp.org/ns/trellis#PreferAudit'" 'http://localhost:8080/?ext=acl'
$ [
    {
      "@id": "http://localhost:8080/#auth",
      "http://www.w3.org/ns/auth/acl#mode": [
        {
          "@id": "http://www.w3.org/ns/auth/acl#Read"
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
    },
    {
      "@id": "http://localhost:8080/#auth1",
      "http://www.w3.org/ns/auth/acl#mode": [
        {
          "@id": "http://www.w3.org/ns/auth/acl#Control"
        },
        {
          "@id": "http://www.w3.org/ns/auth/acl#Write"
        },
        {
          "@id": "http://www.w3.org/ns/auth/acl#Read"
        }
      ],
      "http://www.w3.org/ns/auth/acl#agent": [
        {
          "@id": "http://sinopia.io/users/cmharlow"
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

# Groups (Containers)

## Create Group Container (always within Base Container)

Metadata to be put on the base container (`pcc.jsonld`):

```
{
  "@context": {
    "dcterms": "http://purl.org/dc/terms/",
    "ldp": "http://www.w3.org/ns/ldp#" },
  "@id": "http://localhost:8080/",
  "@type": ["ldp:Container", "ldp:BasicContainer"],
  "dcterms:title": "PCC Group"
}
```

Command to create the Group with the above data:

```
$ curl -i -X POST --data-binary @pcc.jsonld -H "Link:<http://www.w3.org/ns/ldp#BasicContainer>; rel='type'" -H "Content-Type:application/ld+json" -H "Slug:pcc" http://localhost:8080/ -u cmharlow:S3cr3t!
$ HTTP/1.1 201 Created
  Date: Thu, 01 Nov 2018 19:23:22 GMT
  Location: http://localhost:8080/pcc
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
  Content-Length: 0
```

## Update Data on Group Container

Metadata to be updated on the base container (`pcc.jsonld`):

```
{
  "@context": {
    "dcterms": "http://purl.org/dc/terms/",
    "ldp": "http://www.w3.org/ns/ldp#" },
  "@id": "http://localhost:8080/",
  "@type": ["ldp:Container", "ldp:BasicContainer"],
  "dcterms:title": "PCC Group",
  "dcterms:author": "http://sinopia.io/cmharlow"
}
```

Command to update data on the Group with the above data:

```
$ curl -i -X PUT --data-binary @pcc.jsonld -H "Content-Type:application/ld+json" http://localhost:8080/pcc -u cmharlow:S3cr3t!
$ HTTP/1.1 201 Created
  Date: Thu, 01 Nov 2018 19:23:22 GMT
  Location: http://localhost:8080/pcc
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/?ext=acl>; rel="acl"
  Content-Length: 0
```

## Delete Group Container

```
$ curl -i -X DELETE http://localhost:8080/pcc -u cmharlow:S3cr3t!                       0 < 12:27:36
$ HTTP/1.1 204 No Content
  Date: Thu, 01 Nov 2018 19:27:49 GMT
  Link: <http://localhost:8080/pcc?ext=acl>; rel="acl"
```

## Get Group Container Data (now deleted)

```
$ curl -H "Accept:application/ld+json" -H "include:'http://www.trellisldp.org/ns/trellis#PreferAudit'" http://localhost:8080/pcc
  {"code":410,"message":"HTTP 410 Gone"}
```

# Resources (RDF Sources)

## Re-create a Group

```
$ curl -i -X POST --data-binary @stanford.jsonld -H "Link:<http://www.w3.org/ns/ldp#BasicContainer>; rel='type'" -H "Content-Type:application/ld+json" -H "Slug:stanford" http://localhost:8080/ -u cmharlow:S3cr3t!
$ HTTP/1.1 204 No Content
  Date: Thu, 01 Nov 2018 19:40:08 GMT
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
```

## Create Resource within Group
Metadata to be put on the base container (`resource1.jsonld`):

```
{
  "@context": {
    "dcterms": "http://purl.org/dc/terms/",
    "ldp": "http://www.w3.org/ns/ldp#" },
  "@id": "http://localhost:8080/stanford/resource1",
  "@type": ["ldp:RDFSource"],
  "dcterms:title": "Sinopia Resource 1",
  "dcterms:description": "I'm whatever you want me to be!"
}
```

Command to create the Resource with the above data in the Stanford group:

```
$ curl -i -X PUT --data-binary @resource1.jsonld -H "Link:<http://www.w3.org/ns/ldp#RDFSource>; rel='type'" -H "Content-Type:application/ld+json" http://localhost:8080/stanford/resource1 -u cmharlow:S3cr3t!
$ HTTP/1.1 201 Created
  Date: Thu, 01 Nov 2018 19:45:59 GMT
  Content-Location: http://localhost:8080/stanford/resource1
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/stanford/resource1?ext=acl>; rel="acl"
  Content-Length: 0
```

## Get Resource Data

```
$ curl -i http://localhost:8080/stanford/resource1
$ HTTP/1.1 200 OK
  Date: Thu, 01 Nov 2018 19:47:18 GMT
  Last-Modified: Thu, 01 Nov 2018 19:45:59 GMT
  Vary: Accept
  Vary: Prefer
  Vary: Accept-Datetime
  Content-Type: text/turtle
  Link: <http://www.w3.org/ns/ldp#Resource>; rel="type"
  Link: <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
  Link: <http://localhost:8080/stanford/resource1>; rel="self"
  Link: <http://localhost:8080/stanford/resource1>; rel="original timegate"
  Link: <http://localhost:8080/stanford/resource1?ext=timemap>; rel="timemap"; from="Thu, 1 Nov 2018 19:45:59 GMT"; until="Thu, 1 Nov 2018 19:47:18 GMT"; type="application/link-format"
  Link: <http://localhost:8080/stanford/resource1?version=1541101559000>; rel="memento"; datetime="Thu, 1 Nov 2018 19:45:59 GMT"
  Link: <http://localhost:8080/stanford/resource1?ext=acl>; rel="acl"
  Accept-Patch: application/sparql-update
  Link-Template: <http://localhost:8080/stanford/resource1{?version}>; rel="http://mementoweb.org/ns#Memento"
  Link-Template: <http://localhost:8080/stanford/resource1{?subject,predicate,object}>; rel="http://www.w3.org/ns/ldp#RDFSource"
  ETag: W/"fb8507cffa4015bb7970618772f92bb2"
  Allow: GET,HEAD,OPTIONS,PATCH,PUT,DELETE
  Cache-Control: no-transform, must-revalidate, max-age=86400
  Vary: Accept-Encoding
  Content-Length: 899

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

  <http://localhost:8080/pcc2/>
          dc:description  "I'm whatever you want me to be!" ;
          dc:title        "Sinopia Resource 1" .
```


# Profiles (Non-RDF Sources)

## Create Profile within Group


## Update Profile


## Delete Profile


## Get Profile

# Rough Notes on WIP LDP & Overall Server Specifications

#### GET
* Support HTTP GET method for resources.
* LDP servers must respond with JSON-LD representation of the requested LDP-RS when the request includes an Accept header specifying application/ld+json or is absent.

#### POST (Create resource in Provided Group URI)
* Clients can create resources via POST to a group, via PUT, or any other methods allowed for HTTP resources.
* Clients should create member resources by submitting a representation as the entity body of the HTTP POST to a known group. If the resource was created successfully, LDP servers must respond with status code 201 (Created) and the Location header set to the new resource’s URL. Clients shall not expect any representation in the response entity body on a 201 (Created) response.
* When a successful HTTP POST request to a LDPC results in the creation of a LDPR, a containment triple must be added to the state of the LDPC whose subject is the LDPC URI, whose predicate is ldp:contains and whose object is the URI for the newly created document (LDPR). Other triples may be added as well. The newly created LDPR appears as a contained resource of the LDPC until the newly created document is deleted or removed by other methods.
* LDP servers that allow creation of LDP-RSs via POST must allow clients to create new members by enclosing a request entity body with a Content-Type request header whose value is text/turtle [turtle].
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

#### DELETE

* LDP servers remove the resource identified by the Request-URI in response to a successful HTTP DELETE request. After such a request, a subsequent HTTP GET on the same Request-URI usually results in a 404 (Not found) or 410 (Gone) status code, although HTTP allows others.

#### HEAD

* Returns same headers as GET

#### PATCH (partial update)

* LDP servers are recommended to support HTTP PATCH as the preferred method for updating a LDPC's minimal-container triples.

#### OPTIONS

* Support HTTP response headers for HTTP OPTIONS for the HTTP GET method.
* must include an Accept-Patch HTTP response header on HTTP OPTIONS requests, listing patch document media type(s) supported by the server.
* When responding to requests whose request-URI is a LDP-NR with an associated LDP-RS, a LDPC server must provide the same HTTP Link response header as is required in the create response.
