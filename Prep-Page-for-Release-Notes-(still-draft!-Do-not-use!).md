# For 1.2.0 (Title: Version v1.2.0 Released)

This is release v1.2.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
* Due to the [deprecation of openjdk release docker images](https://github.com/docker-library/openjdk/issues/505), promregator had to migrate to another release basis (sapmachine). As a side effect, this changed the user and group ids of the promregator files in the docker image (cf. [013c9a093266dccae27e22859dc77cabbed8f461](https://github.com/promregator/promregator/commit/013c9a093266dccae27e22859dc77cabbed8f461))! If you have enhanced the docker image, this may have impact on your docker build process as well. If you use the jar-binary only, you are not affected.
* 1.2.0 comes based on spring-boot 4.1 whereas 1.1.x is still on the (in the meantime deprecated) spring-boot 3.5 train. Integration with Spring Cloud Config has changed significantly. In certain cases, we have observed the following error message to appear:

  ```
  ***************************
  APPLICATION FAILED TO START
  ***************************
  
  Description:
  
  No spring.config.import property has been defined
  
  Action:
  
  Add a spring.config.import=configserver: property to your configuration.
  If configuration is not required add spring.config.import=optional:configserver: instead.
  To disable this check, set spring.cloud.config.enabled=false or 
  spring.cloud.config.import-check.enabled=false.
  ```
  Since 1.2.0-rc2, promregator provides a deviating default for `spring.cloud.config.import-check.enabled` setting it to `false`. You want to have Spring Cloud Config support, you may need to reset this to `true` again.

## Good-To-Know Information / New Features
* none

## Bug fixes
* Inclusion of sustainable fix for issue [#222](https://github.com/promregator/promregator/issues/222) that was provided by [cloudfoundry/cf-java-client#1146](https://github.com/cloudfoundry/cf-java-client/issues/1146) with [version 5.15.0](https://github.com/cloudfoundry/cf-java-client/commit/6aaaa9033c40e2c62ff38d9cd21acf7eee3f454e). The associated workaround was removed.

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [Central Portal](https://central.sonatype.org/publish/publish-portal-guide/) process, primary host is Maven Central), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums.json". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

# For 1.1.8 (Title: Version v1.1.8 Released)

This is release v1.1.8 of Promregator. With this release the following changes are provided:

## Must-Know Information
* none

## Good-To-Know Information / New Features
* none

## Bug fixes
* none

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [Central Portal](https://central.sonatype.org/publish/publish-portal-guide/) process, primary host is Maven Central), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums.json". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

# For 1.0.2 (Title: Version v1.0.2 Released)

This is release v1.0.2 of Promregator. With this release the following changes are provided:

## Must-Know Information
* Due to the execution of [deprecation of openjdk release docker images](https://github.com/docker-library/openjdk/issues/505), promregator had to migrate to another release basis (sapmachine). As a side effect, this changed the group id and user id of the promregator in the image (cf. [013c9a093266dccae27e22859dc77cabbed8f461](https://github.com/promregator/promregator/commit/013c9a093266dccae27e22859dc77cabbed8f461))! As the previous image is no longer available, also all releases in maintenance need to be adjusted as well. The change has no effect on the jar-binary delivery.


## Good-To-Know Information / New Features
none 

## Bug fixes
none

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [Central Portal](https://central.sonatype.org/publish/publish-portal-guide/) process, primary host is Maven Central), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums.json". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

# For 0.12.0 (Title: Version v0.12.0 Released)

This is release v0.12.0 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
none

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [Central Portal](https://central.sonatype.org/publish/publish-portal-guide/) process, primary host is Maven Central), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums.json". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

# For 0.11.1 (Title: Version v0.11.1 Released)

This is release v0.11.1 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
none

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [Central Portal](https://central.sonatype.org/publish/publish-portal-guide/) process, primary host is Maven Central), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums.json". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

# For 0.10.3 (Title: Version v0.10.3 Released)

This is release v0.10.3 of Promregator. With this release the following changes are provided:

## Must-Know Information
none

## Good-To-Know Information / New Features
none

## Bug fixes
none 

## Delivery
This release of Promregator is delivered via the following channels:

1. via jar-binary package for download (see attached)
2. via jar-binary package available on [Maven Central](https://search.maven.org/search?q=g:com.github.promregator) (via the [Central Portal](https://central.sonatype.org/publish/publish-portal-guide/) process, primary host is Maven Central), further OSS Maven mirrors will follow automatically over time)
3. via Docker container available at https://hub.docker.com/r/promregator/promregator/

You may verify the consistency of your download using the hash values/checksums provided in the attached file ending with ".hashsums". Signatures using GPG are also available on Maven Central. All signatures are signed using [Promregator's official signing key](https://github.com/promregator/promregator/wiki/Official-Public-Key-of-Promregator).

