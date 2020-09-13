# The Jenkins server

## Purpose and what you can expect

Verification of gerrithub changes polled every 8 hours.

Update of mvn site and deploy of snapshots.

## How the Jenkins server is set up

Using vagrant and ansible.

1. The argouml-gen repo, setup/vbox contains an 01_install.sh that contains the required pckages.
2. Use vagrant to set-up and start.
3. Add credentials to Jenkins (see below).

### Credentials in Jenkins
In the Store scoped to Jenkins, in the Global credentials do Add Credentials for these three credentials:
 * Gerrithub User for Verification:
    This is used by the gerritReview command to Verify a change.
    * Kind: Username with password
    * Scope: Global
    * Username: the user name of the github user that is member of the ArgoUML-verifiers group on gerrithub. 
    * Password: The HTTP Credentials of the user on gerrithub.
    * ID: gerrithub-user
    * Description as above.
 * Scripted user for Github:
    This is used to upload gh-pages from the github-organization jobs.
    * Kind: Username with password
    * Scope: Global
    * Username: the user name of the github user that is member of the acting-from-scripts group (secret) on github. 
    * Password: The Personal access token of the user on github. This token requires the repo and user:email scopes.
    * ID: github
    * Description as above.
 * ID: sonatype (User for uploading snapshots.) with the user name and password used to upload snapshots at sonatype.

* Add a Maven settings file with ID: github. Add the Server Credentials for Scripted user for Github with ServerId github.
* Add a Maven settings file with ID: sonatype. Add the Server Credentials for User for uploading snapshots with ServerId sonatype-nexus-snapshots.
* Add a Credentials System called System.

