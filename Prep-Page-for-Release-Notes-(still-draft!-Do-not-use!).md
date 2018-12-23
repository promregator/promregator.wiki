# For 0.6.0 (Title: Version v0.6.0 Released)

This is release v0.6.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
* In case an application Id could not be resolved (e.g. because the application name was misspelled), an ugly error message was logged and discovery was partially broken. Instead a proper warning message is now shown (see [issue #86](https://github.com/promregator/promregator/issues/86)) 
* Only the first 50 applications had been considered in case `applicationRegex` was used in the target configuration. The same might also have happened for spaces and organizations (though that has not been reported so far) (see [issue #85](https://github.com/promregator/promregator/issues/85)) 
* Fixes a situation Single Target Scraping mode, which could lead to a NullPointerException (see [issue #82](https://github.com/promregator/promregator/issues/82))
* Most recent version of Spring Boot and Reactor Netty is being used, hoping that it will resolve a connection issue (see [issue #83](https://github.com/promregator/promregator/issues/83))
* An application with health check type "none" could cause a discovery error. The issue had its root cause in the cf-java-client library. The newer version has been included (see [issue #72](https://github.com/promregator/promregator/issues/72)).
* Implementing a Cloud Foundry Client watchdog, which should detect a broken connection to the Cloud Controller and try to re-establish the connection (see [issue #83](https://github.com/promregator/promregator/issues/83)).

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". That file has been signed by [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).


# For 0.5.5 (Title: Version v0.5.5 Released)

This is release v0.5.5 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
* Implementing a Cloud Foundry Client watchdog, which should detect a broken connection to the Cloud Controller and try to re-establish the connection (see [issue #83](https://github.com/promregator/promregator/issues/83)).

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". That file has been signed by [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

