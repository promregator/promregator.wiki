# For 0.8.0 (Title: Version v0.8.0 Released)

This is release v0.8.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* Adding a new configuration option `cf.watchdog.timeout` which permits changing the Cloud Foundry Watchdog timeout. 
* Adding new configuration options `cf.watchdog.rate` and `cf.watchdog.initialDelay` which permits changing the Cloud Foundry Watchdog frequency and initial delay.
* Adding a new configuration option `cf.watchdog.restartCount` which permits providing an upper number of attempts to reconnect to Cloud Foundry Controller before Promregator tries to restart itself.
* Performance improvement in case of large numbers of orgs/spaces/applications especially when performing initial discovery (see also issue [#157](https://github.com/promregator/promregator/pull/157)). Kudos go to @checketts.
* The logging message "Application id could not be found for org 'x', space 'y' and application 'z'. Check your configuration; skipping it for now" could be raised such often that it caused log flooding. The message has been adapted and moved to be emitted from a dedicated own Logger such that it can be muted by setting `logging.org.cloudfoundry.promregator.scanner.ReactiveTargetResolver.EmptyTarget` to `ERROR` or higher (see also [issue #164](https://github.com/promregator/promregator/issues/164)).
* The configuration option `cf.request.rateLimit` permits throttling Promregator when sending requests to the Cloud Foundry platform. This may help to adapt the load Promregator generates on weak Cloud Foundry Cloud Controller. See also [issue #171](https://github.com/promregator/promregator/issues/171).
* To ensure that a failing Cloud Foundry Cloud Controller is able to recover better and does not get flooded after returning erroneous responses, Promregator now supports "backing off": It will wait a certain amount of time before querying again. Additionally, the amount of time is randomized within certain limits. The "backing off interval" can be configured via `cf.request.backoff`. See also [issue #171](https://github.com/promregator/promregator/issues/171) and [pull request #174](https://github.com/promregator/promregator/pull/174).

## Bug fixes
* Fixing the case that the configuration option `cf.watchdog` did not work properly. To make it working together with `cf.watchdog.timeout`, the non-working configuration option `cf.watchdog` was renamed to `cf.watchdog.enabled`.
* There were [known direct memory leaks in cf-java-client 3.17.1.RELEASE and earlier](https://github.com/cloudfoundry/cf-java-client/issues/903). Code reading of the correction indicate cases where also Promregator might be affected. The symptom would most likely comprise of "OutOfMemory" situations. A final verification was not possible though (see also [issue #155](https://github.com/promregator/promregator/issues/155)).
* Includes an upgraded version of the underlying [Cloud Foundry Client library](https://github.com/cloudfoundry/cf-java-client). This solves a memory leak of the direct memory pool, which only surfaced on expiry of the CF tokens (see also [cf-java-client#1029](https://github.com/cloudfoundry/cf-java-client/pull/1029)). Promregator is also affected by this. Kudos go to @checketts and @warlockza. 
* On connection resets it may have happened that the previous connection pool (open connections and associated threads) have been leaked. This could have led to a resource leak. The resources are released explicitly now (see also [issue #161](https://github.com/promregator/promregator/issues/161)).
* The docker images created for 0.7.3 and 0.7.4 had installed a mixture of OpenJDK8 and OpenJDK11. This leads to a failure on startup when using usual start parameters (see also [issue #169](https://github.com/promregator/promregator/issues/169)).
* Specifying a target which did not have a fully-specified `orgName` while having enabled the new Caffeine Cache led to `NullPointerException`s (see also [pull request #172](https://github.com/promregator/promregator/pull/172)).
* Applications which have malformed metric documents may cause the scraping to fail with a NullPointerException. The coding has been made more robust to handle this (see also [pull request #175](https://github.com/promregator/promregator/issues/175)).
* Patches of dependent libraries provided due to possible security concerns (Note: This is was done as preventive measure. There is no vulnerability known as of writing) (see also [issue #179](https://github.com/promregator/promregator/issues/179) and [issue #183](https://github.com/promregator/promregator/issues/183))

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html) process, primary host is [OSS Sonatype](https://oss.sonatype.org/#nexus-search;quick~com.github.promregator), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

# For 0.7.7 (Title: Version v0.7.7 Released)

This is release v0.7.7 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
* Included newer version of Cloud Foundry Java Client Library, incorporating additional security bug fixes (Note: This is was done as preventive measure. There is no vulnerability known as of writing) (see also [issue #183](https://github.com/promregator/promregator/issues/183))
* Included newer version of Coffeine Library, Netty Library, JSON Sanitizer and Jackson Databind, incorporating additional security bug fixes (Note: This is was done as preventive measure. There is no vulnerability known as of writing)

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [OSSRH](https://central.sonatype.org/pages/ossrh-guide.html) process, primary host is [OSS Sonatype](https://oss.sonatype.org/#nexus-search;quick~com.github.promregator), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).


# For 0.6.5 (Title: Version v0.6.5 Released)

This is release v0.6.5 of Promregator. With this release the following changes are provided:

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



