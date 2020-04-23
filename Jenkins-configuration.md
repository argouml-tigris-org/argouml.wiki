# The Jenkins server

## Purpose and what you can expect

Verification of gerrithub changes polled every 8 hours.

Update of mvn site and deploy of snapshots (not in place).

## How the Jenkins server is set up

* Ubuntu18 running in a virtualbox

### The following programs are required to be installed on top of the Ubuntu for this to work

* jenkins (with Pipeline Maven Integration Plugin and Gerrit Code Review plugin. Github plugins not used). 
* git
* maven
* docker (for some reason the snap version doesn't work).

### The following tool configuration is required:

Docker:
```
sudo docker pull maven:3-ibmjava-8
sudo docker volume create --name maven-repo
```

Jenkins:

If running jenkins in docker
```
sudo docker volume create --name jenkins-data
sudo docker pull jenkinsci/blueocean
```
starting with
```
sudo docker run -u root --rm -d -p 8080:8080 \
    -v jenkins-data:/var/jenkins_home \
    -v /var/run/docker.sock:/var/run/docker.sock \
    --name jenkins \
    jenkinsci/blueocean
```
else unistall apparmor and
```
sudo usermod -a -G docker jenkins
```
* One multibranch job with a Gerrit Source for each gerrit project, configured against  https://review.gerrithub.io/argouml-tigris-org/argouml, https://review.gerrithub.io/argouml-tigris-org/argouml-csharp, ... This uses Jenkinsfile in each of the projects to build gerrithub changes.
* One Github job configured against the argouml-tigris-org organization using scripts in the argouml-gen project. This builds the master branch only and publishes the maven site in the gh-pages branch in each project.

### Setting this virtual host up automatically
There is an ambition to set this up more or less automatically using vagrant and ansible.

### Credentials in Jenkins
Add a Maven settings file with ID: github.
Add a Maven settings file with ID: sonatype.
Add a Credentials System called System.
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
