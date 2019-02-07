### If starting from scratch:

#### Creating Group

```
curl -i -X POST --data-binary @sinopia_server/dev-fixtures/sinopia-developers-group-container.jsonld -H 'Link: <http://www.w3.org/ns/ldp#BasicContainer>; rel="type"' -H "Content-Type:application/ld+json" -H "Slug:sinopia" http://trellis.development.sinopia.io:8080 -u ndushay:S3cr3t!
```

### Writing Templates to Group