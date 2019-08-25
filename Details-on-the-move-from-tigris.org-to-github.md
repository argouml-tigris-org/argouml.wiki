A description on how some of the repositories are treated when moving to github.

# For each project on Tigris

* Each project PROJECT.tigris.org will become a github repository argouml-tigris-org/PROJECT.
* All history is moved.
* A tigris username will become _The registered Full name at Tigris_ <_username_@tigris.org>
* trunk will become master branch, all branches and tags are preserved.
* A tag GITHUB_IMPORT is created to reflect what version that was imported.
* After the import the www directory is moved to the organizations www archive where it is stored as old pages. See https://argouml-tigris-org.github.io/. It is then removed from the repository as a commit (the history is preserved).

## Exceptions

* branches from the argouml-db project are not preserved. The svn to git conversion tool fails when a branch name contains a space.
* The argouml-groovy and argouml-module-generator projects cannot be accessed from Tigris. I consider their contents lost.
* The history of the www pages of the argouml-gen project is excluded from the argouml-gen Git Repository.
* The projects with i18n (argouml-COUNTRYCODE.tigris.org) will have their Github repository renamed to argouml-tigris-org/argouml-i18n-COUNTRYCODE.
* The following projects are considered empty and not moved: argouml-ada, argouml-atl, argouml-ca, argouml-delphi, argouml-hi, argouml-ja, argouml-javascript, argouml-niem, argouml-pascal, and argouml-tr.

# The bigger picture
Everything moves to github. When the transition is complete, nothing on tigris.org is used or needed. Rationale: There is a risk that tigris will be shut down.

The status of the old developer wiki in the argoul.tigris.org project is unclear. Relevant and applicable parts should be moved to this wiki. The work to harvest it is ongoing.
