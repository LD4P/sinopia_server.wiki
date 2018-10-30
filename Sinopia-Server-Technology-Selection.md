# Selections

For the server's primary LDP functions (i.e. Linked Data ReST API), we plan to use a Trellis ([trellis-ext-db](https://github.com/trellis-ldp/trellis-ext-db/)) implementation that writes to a Postgres database and supports LDN messaging. This selection is based on the criteria below, and it requires some extensions to the codebase or changes in expectations for clients (primarily around identifier minting). We still expect that this server will be deployed to AWS (updated architectural diagram forthcoming) using Docker and ECS. 

# Outstanding Work
- [ ] Finish Swagger Specification for Sinopia Server
- [ ] Write sample payload data & HTTP requests (using cURL) for all routes in the above Swagger specification.
- [ ] Update AWS Architectural / infrastructure diagrams to reflect new selection
- [ ] Dockerize our fork of the codebase as it stands; 
- [ ] Write extensions or shims:

# Server Requirements

* Server that feeds a ReST API to CRUD Groups & Resources within those Groups with appropriate User-based Authorizations applied at the Group-level
* Efficient way to "export" (read) all resources within a Group

# Implementation Decision Points

- [X] Follows adequate developer & devOps practices (e.g. actually has tests, has maintainer[s], has deployment strategies, etc.)
- [X] Supports Postgres database for back-end
- [X] Messaging mechanism for materializing or updating materializations of data at the resource and group levels in things like search indices
- [ ] Supports passing in multiple, possibly unnamed, possibly pointing to each other resources in one request for CRUD (or some way to break that multiple resources up) 
  - Trellis can't do this natively? Want to add this as an extension to Trellis, as some sort of class that is always called upon to break apart multi-resource (multi-subject) JSON-LD into multiple database calls / records.
  - This requires the following question (identifier minting) to occur in the client, or if not, then we write our own subset of RDF serialization specification that allows arrays of RDF resources with internal pointers (a la BFE's current output).
- [ ] Supports minting of identifiers with UUIDs or other independently-minted identifiers
  - Based on the above, requesting this become UUIDs that are applied in the client.
- [X] Authorizations based on user's authentication (JWT or basic auth or whatever) & web ACL docs (following full HTTP expectations) that indicate what a user can perform on resources within a group. Will also need an administrator set of permissions for actions on Groups themselves.
  - Trellis expects users to be represented by WebIDs, however these can be "fake" (i.e. consistent but not resolvable).
- [ ] Support for export of all resources within a group (not including webacl documents).
  - Trellis doesn't support this. Will need an add this, possibly as a simple, "side car" Postgres export script / app.
- [ ] Generates provenance / history of who changes what (in logs? related to memento? in notifications?)
  - Seems like LDN captures this at the granularity we need, and pointing possibly to Memento versions of the resource *if we can add a timestamp to the LDN notification*. We would want these notifications to go to a SQS queue, so that needs to be added to Trellis (current implementation of which only emits JMS and Kafka messages).
- [X] Some way to easily deploy this server code (including Trellis and any extensions) to a ECS cluster that connects to an external database (RDS) and leverages Docker to ship the image.
  - Dockerize the `trellis-ext-db` pre-packaged binary release and JVM (8 or higher) to run the binary
    - or dockerize our custom build if we're deploying our forked version of `trellis-ext-db`
  - Have way for docker image to connect to AWS RDS (postgres) over trellis configs for jdbc URL
  - Support keeping core permissions seed data to be re-added after all Postgres wipes, independent of `trellis-ext-db` (aka server application) re-deploys (i.e. always seed a fresh Postgres database with the core administrators that can act on the top-level container, e.g. `/repository/`)