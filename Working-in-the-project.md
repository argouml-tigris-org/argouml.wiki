Here is a brief description on how to use the CM tools to make improvements to ArgoUML.
# Normal development cycle
1. `repo sync` # to get all changes from upstream.
1. `repo start `_your_local_topic_branch_name_` --all` # Create a branch to work on.
1. `cd argouml` # Work in the projects in turn.
1. Make the change.
1. Build and test.
1. Commit the change.
1. `repo upload` # Upload your work for review.
1. Monitor the created changes at https://review.gerrithub.io. This could involve making more changes, `git commit --amend` and `repo upload` a patched change.
1. Eventually the change is Code-Reviewed and Verified and Submitted. If a change is not immediately commented on Code-Reviewed and Verified, mail Linus.
1. For details on how to move around between branches to work on other changes while waiting, see the repo documentation.

# Review work
1. Go to https://review.gerrithub.io
1. Find all argouml-tigris-org projects.
1. Comment on all suggested changes and give them their score.

# Setup the environment
1. Install git, repo, ssh
1. Unless you have done so before, create your github.com account and set up the ssh key.
1. Unless you have done so before, create your gerrithub.io account with your github.com credentials.
1. Configure ssh to use your github user name when contacting gerrithub 

```
Host review.gerrithub.io
    User YOUR-GITHUB-USER-NAME
```

5. Create a new directory for your work and cd to it.
1. `repo init -u git@github.com:argouml-tigris-org/manifest.git` # Set up repo and download the list of argouml projects.
1. `repo sync` # Download all argouml projects from github.

# Using gerrithub to review changes in the list of projects
Initialize with `repo init -u ssh://review.gerrithub.io:29418/argouml-tigris-org/manifest.git` instead.