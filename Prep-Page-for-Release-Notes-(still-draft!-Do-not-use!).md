# For 0.2.0

This is release v0.2.0 of promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* Promregator now supports the new **Single Target Scraping Mode** (see also the new [documentation page](https://github.com/promregator/promregator/blob/master/docs/documentation.md)). It allows to return back the control of scraping to Prometheus itself. Note though, that the current mode (Single Endpoint Scraping Mode) still is the recommended one.
* Promregator now supports inbound authentication using HTTP Basic Auth (issue [#17](https://github.com/promregator/promregator/issues/17)). The configuration documentation has been adjusted accordingly. 
* Introduced option `cf.skipSslValidation` to allow running against Cloud Foundry API instances, which only have a self-signed certificate (one part of [issue #36](https://github.com/promregator/promregator/issues/36)).

## Bug fixes
* Limitation that `cf.proxyHost` may not have contained a hostname (but only an IP address) is fixed by a workaround (the underlying library still is broken).
* Invalidly prefixing `cf.proxyHost` and/or `cf.api_host` is being checked and an improved error message is returned (one part of [issue #36](https://github.com/promregator/promregator/issues/36))


## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/