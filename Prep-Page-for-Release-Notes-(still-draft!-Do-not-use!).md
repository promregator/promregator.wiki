# For 0.7.0 (Title: Version v0.7.0 Released)

This is release v0.7.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* Added support for JSON-formatted logging (see also [#120](https://github.com/promregator/promregator/issues/120))
* Separation of proxy configuration between API host (CFCC) and application containers, deprecating `cf.proxyHost` and `cf.proxyPort`. The two options still work in a compatible manner, but shall not be used anymore. Use `cf.proxy.host`, `cf.proxy.port`, `promregator.scraping.proxy.host` and `promregator.scraping.proxy.port` instead (see also [#128](https://github.com/promregator/promregator/issues/128))

## Bug fixes
* Due to [a bug in Tomcat 9.0.22](https://bz.apache.org/bugzilla/show_bug.cgi?id=63570), target IP addresses/hostnames of the discovery response could return the address of the caller instead of the Promregator server (see also [#119](https://github.com/promregator/promregator/issues/119)).
* [Pull Request 125](https://github.com/promregator/promregator/pull/125) / [Issue 126](https://github.com/promregator/promregator/issues/126) gave reason that Promregator might be vulnerable to a denial of service attack based on manipulated file names on compressed artifacts (CVE-2019-12402), as it transitively uses `org.apache.commons:commons-compress`. As of writing there are no known attacks on this and no place is known where the vulnerability could be exploited. Yet, to eliminate any risk, the affected libraries have been updated to a version where a security fix (provided by the library authors) is available.
* Additional sanitation is introduced for JSON responses provided by the OAuth authentication server in case of using OAuth2XSUAA credentials for scraping ([#126](https://github.com/promregator/promregator/issues/126)).

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html) process, primary host is [OSS Sonatype](https://oss.sonatype.org/#nexus-search;quick~com.github.promregator), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).


# For 0.6.4 (Title: Version v0.6.4 Released)

This is release v0.6.4 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* Separation of proxy configuration between API host (CFCC) and application containers, deprecating `cf.proxyHost` and `cf.proxyPort`. The two options still work in a compatible manner, but shall not be used anymore. Use `cf.proxy.host`, `cf.proxy.port`, `promregator.scraping.proxy.host` and `promregator.scraping.proxy.port` instead (see also [#128](https://github.com/promregator/promregator/issues/128))

## Bug fixes
none

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html) process, primary host is [OSS Sonatype](https://oss.sonatype.org/#nexus-search;quick~com.github.promregator), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).


# For 0.5.10 (Title: Version v0.5.10 Released)

This is release v0.5.10 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
none

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". That file has been signed by [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

