# For 0.4.0 (Title: Version v0.4.0 Released)

This is release v0.4.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* New metric `promregator_request_size` exposed, which provides information about the size of the scraping document retrieved from targets.


## Bug fixes
* Fixed error message by Prometheus due to `promregator_scrape_duration_seconds` not having label values, if running in Single Target Scraping mode (see issue [#52](https://github.com/promregator/promregator/issues/52)).
* Labels containing a closing curly bracket are now passed properly through Promregator (see PR [#55](https://github.com/promregator/promregator/pull/55)).
* Catalina's Session Cache is disabled to avoid unnecessary memory consumption (see also issue [#54](https://github.com/promregator/promregator/issues/54)).
* Support for triggering major garbage collection periodically to prevent OutOfMemory dumps (see also issue [#54](https://github.com/promregator/promregator/issues/54)).

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/