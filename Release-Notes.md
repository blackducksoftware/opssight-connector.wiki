# Version 2.1.0
* CRD-based deployment
* Federator container
* OpsSight scans against multiple Hubs

## Bugfixes

# Version 2.0.3
* Added support for Red Hat OpenShift version 3.10.
* Introduced the following installation command line parameter:
> -a,--annotation-interval-seconds option <value in seconds>
> This parameter determines how often the OpsSight Connector polls for new annotation data. The default value is 30 seconds. If you would like less latency in the emergence of updated annotations and labels, you can reduce this value at the expense of slightly greater resource usage.
* Built with latest container updates for improved security rating in Red Hat Container Catalog.
* Resolved an issue that caused the OpsSight Connector to be unable to pull images from a registry which caused the OpsSight Connector to stop scanning new images.

# Version 2.0.2
* Introduced usability improvements in the display of OpsSight data in the Black Duck UI. Secure Hash Algorithm (SHA) hashes were removed from the project name, and the version name was changed to be the image tag, plus a hyphen, plus the SHA message digest.
* Added a priority queue mechanism that gives preference to scanning images that are running in pods over images that are sitting latent in a container registry.
* Introduced a circuit breaker that causes the OpsSight Connector to suspend future scans and suspend talking to Black Duck for vulnerability updates if Black Duck becomes unresponsive due to heavy loading.
* Modified the way OpsSight annotates objects to match the OpenShift specification.
* Reintroduced remediation guidance (update recommendations) in the Black Duck UI for OpsSight data, beginning with Hub version 4.7.0.

# Version 2.0.1
* Added support for Black Duck Hub version 4.7.0.
* Changed OpsSight Connector Scanner image to CentOS.

# Version 2.0.0
* Added support for native Kubernetes and OpenShift.
* Publishes metrics for all container statuses, embeds an optional Prometheus server, with the overall main metrics source of opssight-core:3001/metrics.