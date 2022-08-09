# The Jenkins server

## Purpose and what you can expect

Verification of gerrithub changes polled every 8 hours.

Update of mvn site and deploy of snapshots.

## How the Jenkins server is set up

### Using vagrant and ansible:

1. The argouml-gen repo, setup/vbox contains an 01_install.sh that contains the required pckages.
2. Use vagrant to set-up and start.
3. Add credentials to Jenkins (see below).

### Using the snap of jenkins:

This currently requires the latest/beta channel of Jenkins (2.325) because of problems with getting a working set of modules loaded in Jenkins.

1. Install the snap version of jenkins `sudo snap install jenkins --classic` and docker.
2. Add the following modules in the wizard:
   * Folders `cloudbees-folder`
   * OWASP Markup Formatter `antisamy-markup-formatter`
   * Build Timeout `build-timeout`
   * Config File Provider `config-file-provider`
   * Credentials Binding `credentials-binding`
   * Timestamper `timestamper`
   * Workspace Cleanup `ws-cleanup`
   * JUnit `junit`
   * Warnings Next Generation `warnings-ng`
   * Pipeline `workflow-aggregator`
   * GitHub Branch Source `github-branch-source`
   * Pipeline: Stage View `pipeline-stage-view`
   * Conditional BuildStep `conditional-buildstep`
   * Multijob `jenkins-multijob-plugin`
   * Parameterized Trigger `parameterized-trigger`
   * Git `git`
   * GitHub `github`
   * Matrix Project `matrix-project`
   * Mailer `mailer`
1. Add the following plugins to Jenkins:
   * Docker Pipeline `docker-workflow`
   * Docker Commons `docker-commons`
   * Gerrit Code Review `gerrit-code-review`
   * Pipeline Maven Integration `pipeline-maven`
   * Remote Jenkinsfile Plugin `remote-file`
1. Create the credentials according to the description below.
1. Create the volume maven-repo in docker `docker volume create maven-repo` and set the rights on it `docker run --rm -v maven-repo:/mr maven:3-ibmjava-8 chmod 777 /mr`.
1. Copy the configuration files:
   * `sudo cp -r setup/vbox/provisioning/jenkins-jobs/{argouml-for-gerrithub,github-organization} /var/snap/jenkins/current/jobs/`
1. In Jenkins: Reload the configuration from disk.
1. In the `github-organization` job scan and then run the found jobs in the following order: `tools`, `testmodels`, `parentpom`, `argouml`, `test-i18-properties` and then everything else including scanning the Gerrithub job.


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

