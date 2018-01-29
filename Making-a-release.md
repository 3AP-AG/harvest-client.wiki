## How to create a release

* Decide on the next version number = $version
* Branch off of develop and create a branch release/$version
* Make at least one commit increasing the version number in build.gradle
* Wait on circleci tests.
* Make more changes as needed to fix failing unittests. 
* Merge release branch into master and develop, and tag the master merge commit with "v" + $version
