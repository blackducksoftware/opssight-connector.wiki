## Introduction

This page describes how to install **OpsSight Connector** using **[Synopsys Operator](https://github.com/blackducksoftware/synopsys-operator/wiki)**.

## Prerequisites

If you do not already have Synopsys Operator installed, go to the [Synopsys Operator Installation Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Installation-Guide) and follow the instructions to install it, then proceed with the OpsSight Connector installation steps.

For a full list of requirements for the entire OpsSight solution, see the **Requirements** sections in the [[OpsSight Solution Installation Guide]].

## OpsSight Connector Installation Instructions

There are three installation approaches you can take:
1. Quick Install
1. Secure Registry Installation
1. Custom Install

Each is described, below.

Note: OpenShift users should replace "kubectl" with "oc" in the commands, below.

### Quick Install

To install OpsSight Connector with default parameters from Docker Hub, simply run:
```
kubectl create -f https://raw.githubusercontent.com/blackducksoftware/opssight-connector/release-2.2.x/examples/opssight.json
```
The command above will create the standard OpsSight Connector installation. Note that no Black Duck server installation will result from the above command with the default parameters. To create a _custom_ OpsSight Connector configuration, see the "Custom Installation" section, below.

### Secure Registry Installation

Follow the instructions in [[Installing OpsSight Connector from a Secure Registry]] if you wish to pull the OpsSight installation images from a registry other than Docker Hub. One example would be installing from the Red Hat Container Catalog. (Most users will not need to do this.)

### Custom Installation

If you want to take non-default OpsSight Connector configuration values, you must create a custom configuration file. To create a custom configuration file, start with the file here:

```
https://raw.githubusercontent.com/blackducksoftware/opssight-connector/release-2.2.x/examples/opssight.json
```

and edit as needed.  Once you have made the customizations, deploy the OpsSight Connector with a command of the form:
```
kubectl create -f my_custom_config.json
```

Note: See the `examples` directory in this repository for sample opssight initial-configuration files.

Commonly configured parameters are discussed, below.

**enableImagePerceiver**

This value, which defaults to false, specifies whether OpsSight Connector will look for images to scan in the **default OpenShift registry**.  If you are using OpenShift and wish to scan images in the default registry, set this value to "true" in the `perceiver` stanza of the configuration file.

Note: For an example of how to set this value, see the `opssight_image_stream_enabled.json` file in the `examples` directory of this repository.

**namespaceFilter**

This value, which by default is not set, can be used to instruct the OpsSight Connector to scan containers only in a single specified namespace. (By default, all containers in the cluster will be scanned.) To limit scanning to a single namespace, simply provide the name of the namespace to scan.

**enableMetrics**

This value, which defaults to true, specifies whether a Prometheus metrics server is enabled for the OpsSight Connector. Having a metrics server is optional, but highly recommended. It's a great way to learn about OpsSight as well as to learn about your Black Duck server's performance. Set this value to "false" if you plan to collect metrics on your own or have another Prometheus metrics master that you want to use.

**defaultCPU**

This value, which defaults to 300m (300 millicores), is the amount of CPU dedicated to each OpsSight Connector pod.  Unless instructed otherwise, this default should be sufficient for most clusters.

**defaultMem**

This value, which defaults to 1300Mi, is the amount of memory requested for each OpsSight Connector pod. Unless instructed otherwise, this default should be sufficient for most clusters.

**initialCount**

The OpsSight Connector installer process has the ability to immediately deploy one or more Black Duck servers.  The "hub" stanza in the configuration file gives the configuration parameters for deploying Black Duck in this manner. The "initialCount" value, which defaults to "0", indicates how many Black Duck servers are deployed when the OpsSight Connector is installed.  Because the number of configurable Black Duck installation parameters is large, we recommend keeping the default of "0" and installing your Black Duck servers separately, using the instructions described in the [Black Duck Installation Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Black-Duck-Installation-Guide). 

**concurrentScanLimit**

This value, which defaults to 2, specifies how many scans the OpsSight Connector can have active at any given time. This value helps ensure that cluster resources and the Black Duck server are not overloaded if many containers are added to the cluster during a short period of time.

**totalScanLimit**

This value, which defaults to 1000, specifies the maximum number of total scan requests the OpsSight Connector will send to a given Black Duck server. This value helps ensure that the OpsSight Connector will not overwhelm a Black Duck server with too much data. This value could be safely increased by a factor of two or three for Black Duck servers with substantial resources dedicated to them. Contact Synopsys support for guidance in this area.

**imagePullerType**

This value can be used to ensure that OpsSight Connector functions properly in a [CRI-O](https://cri-o.io/) environment. In other words, use this value when your clusters uses an Open Container Initiative (OCI) compatible runtimes rather than Docker runtimes. OpsSight Connector supports CRI-O by leveraging the "[skopeo](https://github.com/containers/skopeo)" container utility. 

To enable CRI-O environment support, set the `imagePullerType` value to `skopeo` in the `imageFacade` stanza as follows:
```
"imageFacade": {
 "imagePullerType": "skopeo"
},
```

For an example of how this is set, consult the `opssight-crio.json` file in the examples directory of this repository.

**internalRegistries**

You can use this configuration setting to allow the OpsSight Connector to pull images from secure registries for scanning. Examples of this would a private Docker registry, or Amazon's Elastic Container Registry (ECR), etc.

To enable pulling images from a private registry, set the `internalRegistries` value in the `imageFacade` stanza as follows:
```
      "imageFacade": {
        "internalRegistries": [{"URL":<<PRIVATE_DOCKER_REGISTRY_URL>>,"User":"<<DOCKER_USER>>","Password":"<<DOCKER_PASSWORD>>"}]
      }
```

**hosts**

By default, the OpsSight Connector will send scan data to all Black Duck instances that:
1. exist in the cluster
1. were installed using Synopsys Operator
1. have a "type" value that exactly matches that of the OpsSight Connector

For example, if:
* your OpsSight Connector was installed with "type" set to "worker"
* your cluster has three Black Duck instances
* two of the three Black Duck instances have "type" set to "worker"
then the OpsSight Connector would distribute scan data "round-robin" to the two Black Duck instances with the matching "type" field.

The `hosts` field allows you to override this behavior and send OpsSight scan data to one more more Black Duck instances *outside the cluster*.

To set this value in an OpsSight Connector JSON file, look for the "blackduck" stanza, then add a "hosts" stanza of the form:
```
   "blackduck": {
     "hosts": [
          "my-black-duck.mycompany.com",
          "10.10.10.10"
        ],
   }
```
The entries in the list should be hostnames or IP addresses.

**type**

Your OpsSight Connector instance will have a "type" designation, and will send scan data to any Black Duck instance that has a matching type.  For example, if your OpsSight Connector's type is "worker" and you have one Black Duck instance whose type is blank and one Black Duck instance whose type is "worker", then the OpsSight Connector will send scan data only to the Hub whose type is "worker".

You can set the type of your OpsSight Connector inside the nested "blackduck" and "blackduckSpec" stanzas as shown below:

```
    "blackduck": {
      "blackduckSpec": {
        "type": "worker"
      }
    }
```

## Post-installation Steps

#### Expose services as needed.

OpsSight Connector services like Prometheus and opssight-core can be exposed for local access using `kubectl port-forward`. Exercise caution making these services available outside the cluster - consult your cluster administrator for guidance.

#### Black Duck server installation

If you did not install a Black Duck instance as part of the OpsSight Connector installation, you should do this now following the [Black Duck Installation Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Black-Duck-Installation-Guide).

Note: Once you install one or more Black Duck servers using Synopsys Operator, OpsSight Connector will load-balance cans to the different Black Duck instances.

## Deleting and Upgrading OpsSight Connector

#### Deleting OpsSight Connector

To delete OpsSight Connector using Synopsys Operator, enter the following command:
```
kubectl delete opssights <opssight name>
```

For more information, refer to the [Synopsys Operator Usage Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Usage-Guide).

#### Upgrading OpsSight Connector

To upgrade OpsSight Connector:

Delete the old version of OpsSight Connector as previously described, then deploy a new instance as previously described.

It may require several minutes for the upgraded OpsSight Connector to synchronize with its Black Duck instance(s).