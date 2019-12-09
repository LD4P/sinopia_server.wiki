# Uh oh, the Cognito user pool is going to get rebuilt!

#### NOTE: This is a first draft of this document!  It's based on AWS documentation, and what we remember from the time the user pool got dropped in dev during the first work cycle.  *Please fix/update these instructions as needed!*


If the user pool definition changes substantially enough, Terraform will be unable to modify it, and will tear down the existing pool and rebuild a fresh one.  This causes a few problems, but is an outage you can plan for:  Ops will know this is coming based on the output of `terraform plan` when they go to deploy changes, and they will coordinate with us before pulling the trigger on such changes (esp on prod).

## Overview of Consequences/Remediation

* The pool will start with a fresh (empty) user list.  This is problematic because:
  * It's now necessary to re-create all user accounts, either by automated or manual means.
    * Even if the accounts are recreated by us in an automated fashion from the user list backups, the users will have to reset their passwords (because, correctly, we're not allowed to get or set Cognito password verfication data, other than being able to issue a temporary password that the user will be forced to change).
    * We're not allowed to set the `sub` attribute for the user, which is half of what determines the user's WebID (which is how the user is identified internally by Trellis).
      * Related: since the pool ID is part of the `iss` string (the other value which is concatenated with `sub` value to get the WebID), the user's WebID would change even if we could specify a value for `sub` (see point 1 in this section).
      * See sinopia_server wiki for more detail on how our Cognito JWT interactions work.
    * Therefore...
      * Given that the values by which the Trellis ACLs identify users will all change, we'll need to rebuild the ACLs and adjust our understanding of Trellis' provenance data.
        * In particular old provenance data will indicate modifications made by users that Trellis no longer knows about (users which also no longer exist in Cognito under that historical WebID).  Therefore, old WebID values will have to be matched to users by e.g. searching the user list backups.
      * Given that we haven't written the code to automatically re-create the Cognito user list, such code will have to be written, or users will have to be asked to recreate their own accounts manually (in addition to having to re-set their passwords regardless of how their accounts are re-created).
      * Procedure for rebuilding the Trellis ACLs and discussion of options for user list recreation are discussed in more detail below.



## What will need to happen to get things working again

### Fixing the builds


* The user pool ID and the client ID will likely both change.  You'll want to update these values in the following places:
  - [ ] For deployment purposes, CircleCI's env vars for the editor (note that there are relevant env vars for each deployed environment): https://circleci.com/gh/LD4P/sinopia_editor/edit#env-vars
    - [ ] _NOTE_: this means you need to trigger a build and push an updated Docker image for the editor.  These values are built into the Docker image so that the compiled client JS code has access to them (since said code will be compiled statically into the image before the container spins up).
  - [ ] For CI purposes,  CircleCI's env vars for the server https://circleci.com/gh/LD4P/sinopia_server/edit#env-vars
  - [ ] If the user pool for development is rebuilt, consider changing the dev configuration defaults (in the codebase) for the following projects.  
    - [ ] https://github.com/LD4P/sinopia_acl/
    - [ ] https://github.com/LD4P/sinopia_server/
    - [ ] https://github.com/LD4P/sinopia_user_backup/
    - [ ] https://github.com/LD4P/sinopia_editor/
    * Deployed containers for these projects get the values for pool ID and client from the container's environment variables, because that's how those containers are defined in Terraform (env var values are passed along automagically from AWS infrastructure and set in the container that gets spun up).
    * Eventually, the [sinopia_exporter](https://github.com/LD4P/sinopia_exporter) will need to log into Trellis as an admin user, since control privileges will be required for exporting provenance metadata (see https://github.com/LD4P/sinopia_exporter/issues/66).  The exporter will then get its values for user pool ID, client ID, and admin login credentials from the environment (due to Terraform definition of container), as is done with the non-editor projects.

### Restoring admin (`http://www.w3.org/ns/auth/acl#Control`) access

Since admin access to Trellis is controlled by Cognito issued JWT, just like regular user access, a user pool rebuild will mean that the ACL entries for admin access will no longer correspond to real users in the pool, essentially locking us out of our data store.  Here's how to remedy this:

1. Re-create (in Cognito) the `COGNITO_ADMIN_USER` specified in https://github.com/LD4P/sinopia_acl/blob/master/config/default.js
2. `ssh` into the running Trellis container:
  * `ssh` into the bastion host for the environment
  * `ssh` into the trellis container
  * Edit the [`auth` section of the `/opt/trellis/etc/config.yml`](https://github.com/LD4P/sinopia_server/blob/master/trellis/etc/config.yml) file on the deployed container by setting `auth` -> `basic` -> `enabled` to `true`.
    * _QUESTION_:  does this require a restart of the container to get picked up?  If so, maybe better to edit the corresponding environment variable (via shortlived terraform change? AWS console?) that the config file pays attention to (`TRELLIS_AUTH_BASIC_ENABLED`), and then restart?
  * Update `/opt/trellis/etc/users.auth` to include a new admin user (don't enable the commented out users!).  The username can be whatever you'd like.  The password should be something secure (e.g. a 20 character random string).  Finally, the WebID should the _old_ WebID that corresponded to the `COGNITO_ADMIN_USER` username before the pool was re-built (see user backup lists, more on those below).  The old WebID is used because that is what the ACL we're about to re-write still contains.  E.g.: `tempAdmin : 20randomcharacterzzz : https://cognito-idp.us-west-2.amazonaws.com/us-west-2_abc1de234/abcd1234-e56f-78ab-cd90-123456efabcd`
    * Per communication with @acoburn during past WebAC troubleshooting:  "If you make changes to that file, you don't need to restart Trellis."
3. `PATCH` the root trellis ACL by `curl`ing against `TRELLISHOST/?ext=acl` (where `TRELLISHOST` is an actual reachable hostname or IP address), specifying
  * The user name and password for the temp admin user you just created under the old WebID.
  * The sparql seen [here](https://github.com/LD4P/sinopia_acl/blob/master/fixtureWAC/rootWAC.sparql.mustache), except replace the `{{{adminAgents}}}` placeholder with `</#control> acl:agent <NEW_WEB_ID_FOR_THE_COGNITO_ADMIN_USER>` (where `NEW_WEB_ID_FOR_THE_COGNITO_ADMIN_USER` is the actual WebID URL for the user you created in step 1 of this "Restoring admin access" section).  _Note_: your new temp admin user will lose control access because the first thing in that sparql is `DELETE WHERE { ?s ?p ?o };` -- you can omit this if you're worried about locking that user out.  See also https://github.com/LD4P/sinopia_server/wiki/Draft-Notes-for-Sinopia-Server-API-Spec#update-acl-permissions-on-base-container and https://github.com/LD4P/sinopia_acl/blob/master/fixtureWAC/rootWAC.sparql.mustache (normally called by https://github.com/LD4P/sinopia_acl/blob/master/src/populateEmptyTrellis.js)
4. Run the `sinopia_acl` container so that the permissions for the root ACL can be re-created fully in Trellis.  This should now be possible because the Cognito user running the `sinopia_acl` script's updates should have been re-created in step 1, and should have been given control access on the root container's ACL in step 3 (bootstrapped via the user that was added in step 2).  Note that the other admin users' Cognito accounts will still need to be re-created (list [here](https://github.com/LD4P/sinopia_acl/blob/master/config/default.js#L7-L19), see also "Rebuilding the user list" section below).
5. `ssh` into the running Trellis container again, and back out of the changes in step 2
  * Edit the [`auth` section of the `/opt/trellis/etc/config.yml`](https://github.com/LD4P/sinopia_server/blob/master/trellis/etc/config.yml) file on the deployed container by setting `auth` -> `basic` -> `enabled` to `false` (or re-disable using the container env var that the configs look for, if that's how you enabled).
  * Remove the entry you added to `/opt/trellis/etc/users.auth` (which should once again have no active entries).

Known issue -- may be surmountable by running `sinopia_acl` locally and tweaking invocation as needed, instead of running container in AWS infrastructure.  Or, we could finish addressing that issue.  May depend on how much warning we have that this is coming and whether we have time to fix the below issue first.
* not successfully updating admin user list:  https://github.com/LD4P/sinopia_acl/issues/83
  * for which we could use better alerts:  https://github.com/LD4P/sinopia_acl/issues/84

At a high level, you're re-allowing Trellis authentication for an account which already has control authorization, but which can no longer get a JWT for its old WebID (because the JWT issuer, AWS Cognito, no longer has a user pool corresponding to the `iss` for the WebID or a user corresponding to the `sub`).  You're briefly re-enabling that access for that old WebID using basic auth, a mechanism we should generally not use for granting access (but which we temporarily must use here till we straighten out the WebIDs in the ACLs to match the JWTs that AWS Cognito will issue going forward).

### Rebuilding the user list

#### Getting the latest user list backup

The list of Cognito user accounts for Sinopia is backed up regularly to an S3 bucket.  You can use Terraform to get the info for the relevant S3 bucket (see the `aws_s3_bucket.cognito-backup.id` property), and then use the AWS CLI tool to retrieve the latest version of the backup file.  You can ask ops for help if you get stuck in this process or need a reminder of how to do it (e.g. configuring Terraform CLI tool, AWS CLI tool credentials, AWS console, etc).

The backup code is here:  https://github.com/LD4P/sinopia_user_backup

#### Recreating the list of users in the newly created Cognito user pool

First, try using the most recent user backup data to import the user list, using the process described in these docs (_not something we've tried yet, may require some JSON to CSV wrangling on the list_): https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-creating-import-job.html

Should that not work, the options would seem to be:
* Use the Cognito user list backup to get a list of email addresses.  Email users explaining beforehand that required maintenance will wipe out their login account for the Sinopia Editor (but not the data they've created).  Do the maintenance.  Email users when it's time for them to recreate their accounts.  or...
* Write some code that uses the AWS CLI tool or equivalent functionality in a language SDK (e.g. JS, Ruby, etc) to use the user list to automate recreating the account list.
  * example CLI command for creating a single user
    ```bash
    # user was verified under same email before, and will be forced to change passowrd anyway, so might as well mark as verified
    #  NOTE: if you try to set "sub" as an attribute (e.g. to get the old sub value back), you'll get an error like:
    #  "An error occurred (InvalidParameterException) when calling the AdminCreateUser operation: Cannot modify the non-mutable attribute sub"
    AWS_ACCESS_KEY_ID='ABCD314159EFGHI' AWS_SECRET_ACCESS_KEY='h1ghlys3cr3trand0mv@lue' aws cognito-idp admin-create-user --region 'us-west-2' --user-pool-id 'us-west-2_ABc1De234'  --username 'sameusernameasbefore' --user-attributes '[ { "Name": "email_verified", "Value": "true" }, { "Name": "email", "Value": "user@institution.edu" } ]'
    ```

### Restoring the rest of the ACL (unnecessary at present -- we don't currently have finer grained access control than what sinopia_acl sets)

The high level steps required would be:
1. iterate over the ACL entries for all resources in Trellis
2. collect the list of extant WebID values
3. for the `sub` part of each old WebID value, find the corresponding new `sub` value
  * One way to do this might be to:
    1. Iterate over the old user dumps, indexing each `sub` value in the dump to its corresponding user name and the current `sub` value for the user (e.g. in an Elastic Search instance).
    2. Iterate over the WebID values in the unmigrated Trellis instance.  Look up each old WebID value in the ES instance, and get the current `sub` value for that user.
    3. Replace each instance in each ACL of old WebID values with new WebID values.  The new WebID can be constructed from the `iss` URL that all users shared (using the new user pool ID) and the `sub` value for the specific user in question.



## Useful links

* https://github.com/LD4P/sinopia_server/wiki/Authentication-and-Authorization-in-Trellis
* https://github.com/LD4P/sinopia_editor/wiki/Login-and-Authentication-to-Trellis
* https://jwt.io/
* https://github.com/trellis-ldp/trellis/wiki/Authentication
* https://github.com/solid/webid-oidc-spec#deriving-webid-uri-from-id-token
* https://github.com/trellis-ldp/trellis/wiki/Authorization

* https://github.com/LD4P/sinopia_acl
  * https://github.com/LD4P/sinopia_acl/blob/master/config/default.js
* https://github.com/LD4P/sinopia_user_backup
  * https://github.com/LD4P/sinopia_user_backup/blob/master/index.js
  * https://github.com/LD4P/sinopia_user_backup/blob/master/src/ExportUsers.js
* https://github.com/LD4P/sinopia_user_backup/issues/1
* https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/admin-create-user.html
* https://github.com/sul-dlss/terraform-aws/blob/master/organizations/development/sinopia/container_definitions/sinopia_cognito_backup.json
* https://github.com/LD4P/sinopia_server/wiki/Draft-Notes-for-Sinopia-Server-API-Spec
* https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/CognitoIdentityServiceProvider.html#listUsers-property
* https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-creating-import-job.html
  * https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-using-import-tool-password-reset.html
* https://github.com/LD4P/sinopia/issues/186
* https://github.com/LD4P/sinopia/issues/224
* https://github.com/sul-dlss/DevOpsDocs/blob/master/projects/sinopia/operations-concerns.md#aws-cognito
