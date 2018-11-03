# For 0.5.0 (Title: Version v0.5.0 Released)

This is release v0.5.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
* The configuration options `cf.request.timeout.routeMapping`, `cf.request.timeout.route`, `cf.request.timeout.sharedDomain`, `cf.request.timeout.process` became obsolete. If you used one of them, you have to check the impact on your scraping. Consider to use option `cf.request.timeout.appSummary` instead. For details refer to the configuration options documentation. 

   Reason for this change is caused by necessary double maintenance of [issue #67](https://github.com/promregator/promregator/issues/67).
* The configuration options `promregator.endpoint.threads` and `promregator.endpoint.maxProcessingTime` have been deprecated in favor of `promregator.scraping.threads` and `promregator.scraping.maxProcessingTime` respectively. If you have sent one of them, you will receive a warning in the logs, which requests you to change the name in your configuration. 

   Reason for this change is caused by a possible misunderstanding of the meaning of the option (see also [issue #70](https://github.com/promregator/promregator/issues/70)).

## Good-To-Know Information / New Features
* Support for regular expressions to be used not just on the name of applications, but also on spaces and organizations (see also [issue #35](https://github.com/promregator/promregator/issues/35)).
* Support for private domains; also improves performance of discovery (see also [issue #64](https://github.com/promregator/promregator/issues/64))
* It is possible to disable label enrichment for metrics scraped. This allows to use label rewriting in Prometheus and thus having one's own set of custom labeling rules (see also [issue prometheus/docs#76](https://github.com/prometheus/docs/pull/1190)). When to use which variant in which mode is described at [Using relabel_configs with promregator.scraping.labelEnrichment](https://github.com/promregator/promregator/wiki/Using-relabel_configs-with-promregator.scraping.labelEnrichment).

  Users upgrading might want to read [Rewriting Rule For __metrics_path__ No Longer Required for Promregator 0.5.0 and Later](https://github.com/promregator/promregator/wiki/Rewriting-Rule-For-__metrics_path__-No-Longer-Required-for-Promregator-0.5.0-and-Later).
* The error message in case of timeouts during the discovery phase has been improved (see also [issue #67](https://github.com/promregator/promregator/issues/67))
* Cache handing of Cloud Foundry requests has been refactored significantly. Configuration options `cf.cache.expiry.*` have been added (see also [issue #67](https://github.com/promregator/promregator/issues/67))
* `cf.target[].applicationRegex` had been case-sensitive before. To be consistent with the behavior of Cloud Foundry, this has been changed to case-insensitive. (see also [issue #76](https://github.com/promregator/promregator/issues/76)).

## Bug fixes
* Improving error handling in case of invalid responses by the CF Cloud Controller or if the answer on metadata does not contain values as expected (see also [issue #65](https://github.com/promregator/promregator/issues/65))
* Metrics received, which do not have any `# HELP` line, may cause a NullPointerException; fixed by adding an empty help string (see also [issue #73](https://github.com/promregator/promregator/issues/73))
* Multiple target configurations, which get resolved and then have discovered the same application multiple times (e.g. by applicationRegex) could have lead to multiple discovery and multiple scraping of the target. Promregator calculates the "distinct target set" now (see also [issue #75](https://github.com/promregator/promregator/issues/75))

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". That file has been signed by [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).



# For 0.4.2 (Title: Version v0.4.2 Released)

This is release v0.4.2 of Promregator. With this release the following changes are provided:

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


# For 0.3.7 (Title: Version v0.3.7 Released)

This is release v0.3.7 of Promregator. With this release the following changes are provided:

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