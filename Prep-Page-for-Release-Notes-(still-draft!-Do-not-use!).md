# For 0.6.0 (Title: Version v0.6.0 Released)

This is release v0.6.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
* The default number of Tomcat worker threads was reduced from 200 to 16. Too high numbers may render Promregator unresponsive and may lead to Out of Memory situations. If you have a high-load environment, you have to check the maximal number of threads which you require (if in Single Target Scraping mode, usually equivalent to the number of concurrent connections to Promregator) and adjust the configuration parameter `server.tomcat.max-threads` accordingly (see [issue #83](https://github.com/promregator/promregator/issues/83)).

## Good-To-Know Information / New Features
* Introduction of `cf.connectionPool.size` and `cf.threadPool.size`, which permits to configure the connection handling and I/O thread pool size in high-load environments. For details on these options refer to the configuration page (see [issue #83](https://github.com/promregator/promregator/issues/83)).
* Also the determination of application identifiers of applications in spaces is cached now. The high number of requests caused major latency to be introduced for several processes (see [issue #83](https://github.com/promregator/promregator/issues/83)).
* Support for encrypted passwords in spring configuration including support for setting the encryption key using Docker Secrets (see [issue #62](https://github.com/promregator/promregator/issues/62) and [issue #88](https://github.com/promregator/promregator/issues/88)).
* To be able to deploy to Maven Central, the groupId of Promregator was changed from `org.cloudfoundry` to `com.github.promregator` (see [issue #104](https://github.com/promregator/promregator/issues/104)).
* The disk space footprint of the Docker image got reduced by a rearranged build process (see [issue #106](https://github.com/promregator/promregator/issues/106)).
* Spring Boot version has been updated to the 2.1.x series to fix possible known vulnerabilities (though we are not aware of anything concrete) (see [issue #108](https://github.com/promregator/promregator/issues/108))
* JVM Hotspot Metrics library for Promregator simpleclient library has been updated to the most recent version.

## Bug fixes
* Major flaw in caching system, which may have caused that redundant calls have been sent to the Cloud Controller, practically making almost all cache request behave like cache misses (see [issue #83](https://github.com/promregator/promregator/issues/83)).
* In case an application Id could not be resolved (e.g. because the application name was misspelled), an ugly error message was logged and discovery was partially broken. Instead a proper warning message is now shown (see [issue #86](https://github.com/promregator/promregator/issues/86)) 
* Only the first 50 applications had been considered in case `applicationRegex` was used in the target configuration. The same might also have happened for spaces and organizations (though that has not been reported so far) (see [issue #85](https://github.com/promregator/promregator/issues/85)) 
* Fixes a situation Single Target Scraping mode, which could lead to a NullPointerException (see [issue #82](https://github.com/promregator/promregator/issues/82))
* Most recent version of Spring Boot and Reactor Netty is being used, hoping that it will resolve a connection issue (see [issue #83](https://github.com/promregator/promregator/issues/83))
* An application with health check type "none" could cause a discovery error. The issue had its root cause in the cf-java-client library. The newer version has been included (see [issue #72](https://github.com/promregator/promregator/issues/72)).
* Implementing a Cloud Foundry Client watchdog, which should detect a broken connection to the Cloud Controller and try to re-establish the connection (see [issue #83](https://github.com/promregator/promregator/issues/83)).
* The fetcher thread pool could suffer from resource starvation in case targets did not properly complete and/or close connections. This could go so far that no scraping was possible anymore. The two new configuration options `promregator.scraping.connectionTimeout` and `promregator.scraping.socketReadTimeout` have been introduced to set appropriate timeouts. They become enabled by default (see also [issue #94](https://github.com/promregator/promregator/issues/94)).
* Erroneous cache entries have been kept in the cache for too long. This especially may be harmful, If the cache timeouts are set to high values, such as for the org cache (see also [issue #96](https://github.com/promregator/promregator/issues/96)).
* The locking of cache entries on initial load situations had been done with non-unique lock objects. This may have lead to superfluous requests bypassing the cache. The behavior may be seen at the space or application caches only; the org cache was not affected (see also [issue #100](https://github.com/promregator/promregator/issues/100)).
* The warning message, which is raised in case that two instance targets provide conflicting metric types, has been improved textually (see also [issue #104](https://github.com/promregator/promregator/issues/104)).
* Having entered invalid names for `orgName` or `spaceName` has lead to an `IndexOfOutBoundsException`. The exception were not harmful, but have been removed. (see also [issue #109](https://github.com/promregator/promregator/issues/109)).

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on Maven Central (via [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html))
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).


# For 0.5.8 (Title: Version v0.5.8 Released)

This is release v0.5.8 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
* Erroneous cache entries have been kept in the cache for too long. This especially may be harmful, If the cache timeouts are set to high values, such as for the org cache (see also [issue #96](https://github.com/promregator/promregator/issues/96)).
* The locking of cache entries on initial load situations had been done with non-unique lock objects. This may have lead to superfluous requests bypassing the cache. The behavior may be seen at the space or application caches only ; the org cache was not affected (see also [issue #100](https://github.com/promregator/promregator/issues/100)).
* Spring-Boot (and its dependencies) has been updated to 2.0.9

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". That file has been signed by [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

