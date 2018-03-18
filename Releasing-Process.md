# Documentation on how to release new version

## Create a new major/minor release
1. Create a new "rel-x.y" branch from "master"
2. On "master" bump the version in `pom.xml` to "x.(y+1).0-SNAPSHOT".
3. On "rel-x.y" bump the version in `pom.xml` to "x.y.0"
4. Run the CI Job. It will automatically create a new Docker image; the release file is attached as "archive" to the build
5. Create a [new release in github](https://github.com/promregator/promregator/releases/new) with reference to the current "rel-x.y" branch.
6. On "rel-x.y" bump the version in `pom.xml` to "x.y.1-SNAPSHOT".

## Create a new patch version release
It is assumed that the version in `pom.xml` on the corresponding `rel-x.y` branch is called `x.y.z-SNAPSHOT` *right now*.

1. On "rel-x.y" bump the version in `pom.xml` to `x.y.z`.
2. Run the CI Job. It will automatically create a new Docker image; the release file is attached as "archive" to the build
3. Create a [new release in github](https://github.com/promregator/promregator/releases/new) with reference to the current "rel-x.y" branch. 
4. On "rel-x.y" bump the version in `pom.xml` to "x.y.(z+1)-SNAPSHOT".
