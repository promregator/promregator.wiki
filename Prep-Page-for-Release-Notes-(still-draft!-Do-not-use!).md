# For 0.11.0 (Title: Version v0.11.0 Released)

This is release v0.11.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* Permit usage of Ory oathkeeper in front of targets by introducing new target configuration option `overrideRouteAndPath` ([#215](https://github.com/promregator/promregator/issues/215)/[#216](https://github.com/promregator/promregator/pull/216))

## Bug fixes
* Fixed a performance bug, which may have led to unnecessary requests to CFCC endpoints, if multiple pages are possible for the endpoint ([dc101ff985639395a7202ab3c1805dfa20e9f1ac](https://github.com/promregator/promregator/commit/027d3c30021e454124380e759b3c296bfa883740)/[027d3c30021e454124380e759b3c296bfa883740](https://github.com/promregator/promregator/commit/027d3c30021e454124380e759b3c296bfa883740))
* Bumping to newer spring-boot library version
* Bumping to newer spring-cloud library version
* Bumping to newer json-sanitizer library version
* Bumping to newer token-client library version
* Bumping to newer cf-client-library library version

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html) process, primary host is [OSS Sonatype](https://oss.sonatype.org/#nexus-search;quick~com.github.promregator), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums.json". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

# For 0.10.3 (Title: Version v0.10.3 Released)

This is release v0.10.3 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
none 

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html) process, primary host is [OSS Sonatype](https://oss.sonatype.org/#nexus-search;quick~com.github.promregator), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).


# For 0.9.3 (Title: Version v0.9.3 Released)

This is release v0.9.3 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
* Bumping to newer cf-client-library library version ([#218](https://github.com/promregator/promregator/issues/218))

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html) process, primary host is [OSS Sonatype](https://oss.sonatype.org/#nexus-search;quick~com.github.promregator), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

