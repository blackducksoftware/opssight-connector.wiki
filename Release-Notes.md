## Version 2.2.3
*May 2019*
* Add ability to read Black-Duck-instance-specific configuration.
* Read secure-registry configuration from Kuberentes secrets.
* Support for Kubernetes version 1.14.
* Support for OpenShift 3.11.

## Version 2.2.2
*February 2019*
* Support for Docker-less runtime environments ([CRI-O](http://cri-o.io/))
* Support for Kubernetes 1.13
* Support for rotating authentication tokens

## Version 2.2.1
*January 2019*
* Improved logging during communication issues between OpsSight Connector and Black Duck

## Version 2.2.0
*December 2018*
* Improved testing coverage through ["skyfire" automated testing](https://github.com/blackducksoftware/perceptor-skyfire)
* Moved Synopsys Operator out of OpsSight Connector and into an [independent repo](https://github.com/blackducksoftware/synopsys-operator)
* Improved documentation

## Version 2.1.0
*October 2018*
* Added support for Kuberenetes 1.12.
* Introduced namespace scanning filter, which limits scanning to namespaces with specified labels
* Introduced Black Duck Operator, which leverages Custom Resource Definitions (CRDs) to simplify deployment and management of Black Duck components 
* Ability to distribute OpsSight data across multiple Black Duck instances for improved scalability
* Added support for Black Duck 5.0
* Fixed an issue in which images added by SHA (rather than by Tag) are scanned duplicately

## Version 2.0.3
*September 2018*
* Added support for Red Hat OpenShift version 3.10.
* Introduced the following installation command line parameter:
> -a,--annotation-interval-seconds <value in seconds>
>
> This parameter determines how often the OpsSight Connector polls for new annotation data. The default value is 30 seconds. If you would like less latency in the emergence of updated annotations and labels, you can reduce this value at the expense of slightly greater resource usage.
* Built with latest container updates for improved security rating in Red Hat Container Catalog.
* Resolved an issue that caused the OpsSight Connector to be unable to pull images from a registry which caused the OpsSight Connector to stop scanning new images.

## Version 2.0.2
*August 2018*
* Introduced usability improvements in the display of OpsSight data in the Black Duck UI. Secure Hash Algorithm (SHA) hashes were removed from the project name, and the version name was changed to be the image tag, plus a hyphen, plus the SHA message digest.
* Added a priority queue mechanism that gives preference to scanning images that are running in pods over images that are sitting latent in a container registry.
* Introduced a circuit breaker that causes the OpsSight Connector to suspend future scans and suspend talking to Black Duck for vulnerability updates if Black Duck becomes unresponsive due to heavy loading.
* Modified the way OpsSight annotates objects to match the OpenShift specification.
* Reintroduced remediation guidance (update recommendations) in the Black Duck UI for OpsSight data, beginning with Hub version 4.7.0.

## Version 2.0.1
*July 2018*
* Added support for Black Duck Hub version 4.7.0.
* Changed OpsSight Connector Scanner image to CentOS.

## Version 2.0.0
*May 2018*
* Added support for native Kubernetes and OpenShift.
* Publishes metrics for all container statuses, embeds an optional Prometheus server, with the overall main metrics source of opssight-core:3001/metrics.