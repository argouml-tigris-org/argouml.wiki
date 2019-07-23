A description on how some of the repositories are treated when moving to github.
# Generally

* All history is moved.
* A tigris username will become The registered Full name at Tigris <username@tigris.org>
* trunk will become master branch, all branches and tags are preserved.
* A tag GITHUB_IMPORT is created to reflect what version that was imported.
* After the import the www directory is removed.

# Exceptions

* branches from the argouml-db project are not preserved. The svn to git conversion tool fails when a branch name contains a space.
* The argouml-groovy project was probably never converted to SVN and I can't connect on CVS. I consider its contents lost.

# Then

* www directory from the argouml project will become the contents of the organization's Web Pages.