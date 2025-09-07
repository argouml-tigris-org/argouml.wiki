1. Install the tools repo.
1. Install the testmodels repo.
1. Install the parentpom repo.
1. Install the argouml repo. This relies on static parts in the ad.hoc. https://argouml-tigris-org.github.io/tigris/maven2/ store.
1. Install the test-i18n-properties repo.
1. Install he argouml-cpp repo.
1. Any i18n-repo.
1. Any other repo.

The same steps are probably required when changing versions.

Details:
* test-i18n-properties and argouml-cpp are independent and can be done at the same time.
* The other repos are independent of test-i18n-properties, argouml-cpp and the i18n repos. They can be started immediately after argouml.