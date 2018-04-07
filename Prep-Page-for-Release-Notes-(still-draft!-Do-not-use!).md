# For 0.3.0

This is release v0.3.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
* Support for micrometer-generated metrics added, which may provide a metric sample ending with `_max`.

## Bug fixes
* Made error handling when no org/space/application could be discovered a little more robust (based on feedback provided in [issue #36](https://github.com/promregator/promregator/issues/36))
* Reverting back from V3 API of Org, Spaces and Applications back to V2 APi variant to support nullified `updatedAt` for legacy entities (see also [issue #36](https://github.com/promregator/promregator/issues/36)). The correction is also available with v0.2.1 (downported)
* Providing workaround for aspecial case, where files in `/opt/prometheus/` could not be written in the docker container (see also [issue #39](https://github.com/promregator/promregator/issues/39)).
* Fixed misconfiguration in logging facilities, which prevented that most of the logs have been written to the console.
* Fixed a bug, which could lead to the effect that samples of the same metric (with different label values) have been dropped.

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package (see attached)
2. via Docker container available at https://hub.docker.com/r/promregator/promregator/