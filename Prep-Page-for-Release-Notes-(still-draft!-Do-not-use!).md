# For 0.4.0 (Title: Version v0.4.0 Released)

This is release v0.4.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* New metric `promregator_request_size` exposed, which provides information about the size of the scraping document retrieved from targets.
* Extensive logging of Single Target Scraping Requests could cause clutter and performance issues; logging levels of log messages have been adjusted (changed from INFO to DEBUG, see also issue [#57](https://github.com/promregator/promregator/issues/57))
* The metric `promregator_request_latency` is disabled by default now to prevent performance issues (memory throughput) (see also issue [#56](https://github.com/promregator/promregator/issues/56))
* Caches can now be invalidated by sending HTTP requests to an endpoint. The endpoint can be configured to be auth-protected (see also PR [#53](https://github.com/promregator/promregator/pull/53)).
* Specifying the name of the application now is considered an optional parameter. By this you are able to select "all applications" within a give org/space for scraping (see also PR [#53](https://github.com/promregator/promregator/pull/53)).
* The configuration option `cf.cache.timeout.resolver` has been added to allow specifying how long the result of the mapping between incomplete targets (e.g. the application name was not specified and thus all applications shall be scraped) and the list of effective targets shall be considered valid (see also PR [#53](https://github.com/promregator/promregator/pull/53)).
* The new option `promregator.reactor.debug` allows to set the reactor's framework into debugging mode to facilitate support activities (see also issue [#59](https://github.com/promregator/promregator/issues/59))
* Upgrading to Spring Boot 2.0.2 (esp. propagating security patches from upstream)

## Bug fixes
* Fixed error message by Prometheus due to `promregator_scrape_duration_seconds` not having label values, if running in Single Target Scraping mode (see issue [#52](https://github.com/promregator/promregator/issues/52)).
* Labels containing a closing curly bracket are now passed properly through Promregator (see PR [#55](https://github.com/promregator/promregator/pull/55)).
* Catalina's Session Cache is disabled to avoid unnecessary memory consumption (see also issue [#54](https://github.com/promregator/promregator/issues/54)).
* Support for triggering major garbage collection periodically to prevent OutOfMemory dumps (see also issue [#54](https://github.com/promregator/promregator/issues/54)).
* If running as pre-delivered docker container, the cgroup memory limits are being used for determining the heap memory limits (-Xms and -Xmx) (see also issue [#54](https://github.com/promregator/promregator/issues/54))

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/




# For 0.3.6 (Title: Version v0.3.6 Released)

This is release v0.3.6 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* Extensive logging of Single Target Scraping Requests could cause clutter and performance issues; logging levels of log messages have been adjusted (changed from INFO to DEBUG, see also issue [#57](https://github.com/promregator/promregator/issues/57)) 
* The metric `promregator_request_latency` is disabled by default now to prevent performance issues (memory throughput) (see also issue [#56](https://github.com/promregator/promregator/issues/56))
* If running as pre-delivered docker container, the cgroup memory limits are being used for determining the heap memory limits (-Xms and -Xmx) (see also issue [#54](https://github.com/promregator/promregator/issues/54))
* The new option `promregator.reactor.debug` allows to set the reactor's framework into debugging mode to facilitate support activities (see also issue [#59](https://github.com/promregator/promregator/issues/59))

## Bug fixes
* Reduce memory throughput by applying pre-filter mechanism on Application Instance Scanner (see also issue [#50](https://github.com/promregator/promregator/issues/50)).

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/