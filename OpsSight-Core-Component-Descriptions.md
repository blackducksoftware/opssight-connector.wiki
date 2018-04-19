OpsSight's "Bill of materials" can be found at https://github.com/blackducksoftware/opssight-connector for any given release.

**Container dependencies**

The OpsSight connector containers are naive with respect to the overall system's functionality, which allows them to easily be replaced with different implementations that might fit a certain use case.


```
                                         +---------------+
                                         |               |
                                         |               |
                                         |      core     |
+--------------+----------+              |               |
|              |          |              |               |
| image-getter | scanner  |              |               |
|              |          +-------------->               |
+--------------+----------+              +----+----+-----+
                                              ^    ^
                                              |    |
                                              |    |
                     +-------------------+    |    |   +---------------------+
                     |                   |    |    |   |                     |
                     |   pod-processor   |    |    |   |    image-processor  |
                     |                   +----+    +---+                     |
                     |                   |             |                     |
                     +-------------------+             +---------------------+
```

The processor containers inform the core container of events, and poll it for completed processing.  The scan container polls the core container for work to be done, and updates the core container with the results of that work.  The image-processor and pod-processor are then able to resume their goal of annotating either images, or pods, based on the events they originally submitted to the core container.  The image-getter is a part of the scanner, and both live together in the same pod.  It can be replaced by a non-privileged implementation that is capable of getting docker image exports and saving them.

For details on how to create your own image-getter, see this section: "Building a custom image-getter".

**OpsSight containers and their roles**

- opssight-image-processor: Sends cloud image events which occur on your cluster to opssight-core, and process security scan results for those pods once they are completed.
- opssight-pod-perceiver: Sends pod events to opssight-core, and process security scan results for those pods once they are completed.
- opssight-core: Provides the core API definition and coordination source for receiving events and posting overall system status and progress.  This container manages the OpsSight data model: what has been detected, what has been scanned, what still needs to be scanned, what vulnerabilities were detected.  It is the integration point between the Perceivers, Scanners, and the hub.  It also handles the core logic and features such as hub throttling and error recovery.  The core thinks in terms of docker images, which are uniquely identified by shas.  The atomic unit of work in OpsSight is a docker image: it is what's scanned by the scanners and recorded in the hub.  Since kubernetes pods consist of one or more containers, each of which refer to a docker image, each image can be scanned and combined annotations produced for the pod.  However, the fundamental unit of scanning -- an image -- is unchanged.
- opssight-image-getter: Retreives images using the docker daemon on your host. It is, at its core responsible for getting access to images as .tar files.
- opssight-scanner: Scans images on your cluster using the blackduck hub scan client that your Hub provides.  The current opsight implementation bootstraps the scanner using the blackduck hub's scan client.  This scan client is then used over and over to scan new images.  This means that the scanner is always up to date with the blackduck hub's current version.
- opssight-deployer: Installs opsite on your cluster using internal kubernetes APIs, with wrapper scripts to accommodate openshift/kubernetes specific commands that are typically done (or modified) by administrators.  The opsiwht-deployer uses kubernetes API calls to schedule the above components, their volume mounts, and their security context constraints.
