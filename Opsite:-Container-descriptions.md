Opsite's "Bill of materials" can be found at https://github.com/blackducksoftware/opssight-connector for any given release.

** Container dependencies **

The opsight connector containers are naive with respect to the overall systems functionality, which allows them to easily be replaced with different implementations that might fit a certain use case.


```
                                         +---------------+
                                         |               |
                                         |               |
                                         |      core     |
+--------------+----------+              |               |
|image-getter  |          |              |               |
|              | scanner  |              |               |
|              |          +-------------->               |
+--------------+----------+              +----+----+-----+
                                              ^    ^
                                              |    |
                                              |    |
                     +-------------------+    |    |   +---------------------+
                     |                   |    |    |   |                     |
                     |   pod-perceiver   |    |    |   |    image-perceiver  |
                     |                   +----+    +---+                     |
                     |                   |             |                     |
                     +-------------------+             +---------------------+
```

The Perceiver containers inform's the core container of events, and poll it for completed processing.  The scan container polls the core container for work to be done, and updates the core container with the results of that work.  The perceiver's then again are able to resume their goal of annotating either images, or pods, based on the events they originally submitted to the core container.  The image-getter is a part of the scanner, and both live together, in a pod.  It can be replaced with a non-privileged implementation that is capable of getting docker image exports and saving them.

For details on how to create your own image-getter, see this section: "Building a custom image-getter".

**Opsite containers and their roles**

- opsight-image-perceiver: Sends cloud image events which occur on your cluster to opsight-core, and process security scan results for those pods once they are completed.
- opsight-pod-perceiver: Sends pod events to opsight-core, and process security scan results for those pods once they are completed.
- opssight-core: Provides the core API definition and coordination source for receiving events and posting overall system status and progress.  
- opssight-image-getter: Retreives images using the docker daemon on your host.
- opssight-scanner: Scans images on your cluster using the blackduck hub scan client that your Hub provides.
- opssight-deployer: Installs opsite on your cluster using internal kubernetes APIs, with wrapper scripts to accommodate openshift/kubernetes specific commands that are typically done (or modified) by administrators.