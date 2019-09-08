# The Jenkins server

* Ubuntu18 running in a virtualbox
* apparmor uninstalled => no snap => install jenkins using apt.

## The following programs are required to be installed on top of the Ubuntu for this to work

* jenkins (with Pipeline Maven Plugin and Gerrit Code Review plugin. Github plugins not used). 
* git
* maven
* docker (for some reason the snap version doesn't work).

## The following tool configuration is required:

Docker:
```
docker pull maven:3-ibmjava-8
docker volume create --name maven-repo
```

Jenkins:

```
sudo usermod -a -G docker jenkins
```
* One multibranch job with a Gerrit Source for each gerrit project, configured against  https://review.gerrithub.io/argouml-tigris-org/argouml, https://review.gerrithub.io/argouml-tigris-org/argouml-csharp, ...
* Credentials set-up in Jenkins matching the user that is responsible for the verification in Gerrithub. The group ArgoUML-verifiers is set up and allowed to Score verifications in all argouml projects. The user doing the verification must be a member.