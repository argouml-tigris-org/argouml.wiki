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
The following credentials are needed in the global Store scoped to Jenkins in the global domain for the set-up to work:
* ID: gerrithub-user (Gerrithub User for Verification) with the user name and  password of the github user that i member of the ArgoUML-verifiers group on gerrithub. This is used by the gerritReview command to Verify a change.
* ID: github (Scripted user for Github) with the user name and token created to allow token identification on github. This is used to upload gh-pages from the github-organization jobs.
* ID: sonatype (User for uploading snapshots.) with the user name and password used to upload snapshots at sonatype.
