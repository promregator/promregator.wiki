# For 0.10.0 (Title: Version v0.10.0 Released)

This is release v0.10.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* New Authenticator `OAuth2XSUAACertificate`: Providing support for certificate-based authentication at OAuth2 authentication server for JWT-based outbound authentication at scraping targets (see also [#206](https://github.com/promregator/promregator/pull/206)).
* Refactoring of basic-authentication-based authentication at OAuth2 authentication server for JWT-based outbound authentication at scraping targets (see also [#206](https://github.com/promregator/promregator/pull/206)). Note that this caused deprecation of Authenticator `OAuth2XSUAA`. Use the new Authenticator `OAuth2XSUAABasic` for more clarity instead.

## Bug fixes
* Applications without route assigned may cause a NullPointerException to occur (see also [#203](https://github.com/promregator/promregator/pull/203)).
* Bumping of dependent libraries (see also [#199](https://github.com/promregator/promregator/pull/199)).
* Bumping of dependent libraries (see also [#204](https://github.com/promregator/promregator/pull/204)).
* Bumping of dependent libraries (see also [#212](https://github.com/promregator/promregator/pull/212)).
* Bumping of dependent libraries (see also [#213](https://github.com/promregator/promregator/pull/213)).


## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html) process, primary host is [OSS Sonatype](https://oss.sonatype.org/#nexus-search;quick~com.github.promregator), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).


# For 0.9.2 (Title: Version v0.9.2 Released)

This is release v0.9.2 of Promregator. With this release the following changes are provided:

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

# For 0.8.6 (Title: Version v0.8.6 Released)

This is release v0.8.6 of Promregator. With this release the following changes are provided:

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

