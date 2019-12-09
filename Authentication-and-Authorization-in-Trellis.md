# Authentication and Authorization in Trellis

## Authentication

Sinopia uses Trellis as its backend, and Trellis recommends handling authentication using JWTs (the other option would be basic authentication based on [a static user list in a text file](https://github.com/LD4P/sinopia_server/blob/master/trellis/etc/users.auth) that stores passwords in plaintext, which is of course recommended against for regular production use).  At present, Sinopia outsources user account management to the [AWS Cognito service](https://aws.amazon.com/cognito/).  Users authenticate to Sinopia's Trellis backend by logging into Cognito successfully, obtaining a JWT, and passing that JWT along to Trellis (in the editor, this is handled by React and Redux code that uses the [amazon-cognito-identity-js package](https://github.com/aws-amplify/amplify-js/tree/master/packages/amazon-cognito-identity-js) to communicate with Cognito servers and manage tokens in local storage, and [`sinopia_server`](https://github.com/LD4P/sinopia_server/blob/eec895bd0fa99385105f3ef8aef7858acd1a1732/sinopia_client/test/api/LDPApi.spec.js#L463-L537) SDK code to pass the token along to Trellis).

Depending on how the user obtains their session, they may get a couple different types of token issued to them by Cognito, but the one Trellis cares about is the `idToken`.  Trellis will use the `JWKS` [specified in the config](https://github.com/LD4P/sinopia_server/blob/cf05d8b648cfd3fb598c87d6e0fe03ee24ae87c3/trellis/etc/config.yml#L89) to verify the validity of the user's token.  If Trellis determines that the user's token is invalid, it will respond with a `401` and will not fulfill the request.  If the user's token is valid, Trellis will construct the WebID from the `iss` and `sub` fields of the JWT, and will use WebAC to determine based on the resource's ACL whether the requested operation is permitted.

## Authorization

As of this writing, Sinopia's usage of Trellis grants full `http://www.w3.org/ns/auth/acl#Control` access to a handful of pre-defined users.  Otherwise, any `acl:AuthenticatedAgent` (i.e. anyone with a valid token for an account in the instance's current Cognito user pool) has `acl:Read` and `acl:Write` on all resources (so anyone who can login can edit anything).  All resources are world readable.  For more complete and current information on how Sinopia maintains ACLs in Trellis, see https://github.com/LD4P/sinopia_acl/

Note that because Trellis just checks the validity of a minted JWT, and because there is no way to blacklist JWTs, there exists the edge case where a malicious user can stay logged in for the remainder of their current token's lifetime, even after their account has been disabled.  In such a case, it would be possible to briefly disable all network access to Sinopia, since tokens only live for 1 hour before the user needs to obtain a fresh `idToken` from Cognito (either by logging in again or by using a `refreshToken`, both of which Cognito will reject once the account is disabled).

## Further documentation

For more information on JWT, WebID, WebAC, authentication/authorization in Trellis, and Cognito, see:
* https://jwt.io/
* https://github.com/trellis-ldp/trellis/wiki/Authentication
* https://github.com/solid/webid-oidc-spec#deriving-webid-uri-from-id-token
* https://github.com/trellis-ldp/trellis/wiki/Authorization
