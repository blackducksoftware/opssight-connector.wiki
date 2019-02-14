## Introduction

This page describes how to edit OpsSight configuration parameters, which are stored as config-map values.

## General Configuration Procedure

To make a change to an OpsSight config-map value, the basic procedure is as follows:

1. Bring up the config map for editing with the command `kubectl edit cm opssight -n <my_ns> -o yaml`
1. Change the value of the appropriate environment variable(s)
1. Save the changes to the config map (if using the "vi" editor, save with ":wq")

Once you have saved the new config-map value(s), you may need to restart one or more OpsSight pods. If a pod needs to be restarted for a a change to a given config-map parameter, then the documentation below for that parameter will state which pods must be restarted.

To restart a pod, you can either delete the pod (and have its associated deployment/replication controller restart it automatically), or, you can scale down and up the pod.

#### To restart by deleting

To get the names of the OpsSight pods, use this command:
```kubectl get pods -n <namespace>```

Then delete the pod of your choice with the command:
```kubectl delete pod <pod name>```

#### To restart by scaling down and up

To scale a replication controller down, use this command:
```kubectl scale rc -n <namespace> <rc name> --replicas=0```
Then scale it back up by rerunning the command with the desired replicas value.

## Configuration parameters

The following values can be configured:
* [OpsSight namespace filtering](#opssight-namespace-filtering)
* [CPU usage](#cpu-usage)
* [Memory usage](#memory-usage)
* [Log Level](#log-level)
* [Polling Interval](#polling-interval)
* [Hub Client Timeout of opssight-core container](#hub-client-timeout-of-opssight-core-container)
* [Hub Client Timeout of opssight-scanner container](#hub-client-timeout-of-opssight-scanner-container)
* [Concurrent scan limit](#concurrent-scan-limit)
* [OpenShift Internal Docker Registry](#openshift-internal-docker-registry)

#### OpsSight namespace filtering

Namespace filtering in OpsSight allows you to scan containers in only a single namespace.  This is a way to make targeted demonstrations that don't scan "the entire cluster" at once.
 
To scan a specific namespace, just add a single parameter to the default OpsSight Connector CRD before installing the Connector. Alternatively you could install a 2nd OpsSight that just focuses on one namespace, without altering your other OpsSight instance (but note that you will also be getting scans of images from other namespaces from the 1st OpsSight instance). You could also just keep one OpsSight instance, edit the opssight-core configmap to apply namespace filtering, and then restart the opssight-core pod to apply the changes.

In any case, the following line is what you must add to enable namespace filtering:  
```
NamespaceFilter: blackduck-operator # Name of the specific namespace to be scanned
```

Note: You can only specify one namespace; OpsSight does not support specifying multiple namespaces. By default NamespaceFilter is set to "", in which case all namespaces in the cluster will be scanned.

Note: If you modify this value, you must restart the **pod-processor** pod.

#### CPU usage

Each container in a pod can specify the amount of CPU it requests on a node. The Kubernetes scheduler uses CPU requests to find a node with an appropriate fit for a container. The default CPU request is 300 Millicores.

CPU usage can be changed by modifying the appropriate value in the ConfigMaps and restarting the containers.  The scanner container is the most likely to benefit from increased CPU availability; this will allow it to scan images more quickly.

Note: If you modify this value, you must restart **all** OpsSight Connector pods.

#### Memory usage

By default, a container is able to consume as much memory on the node as possible. In order to improve placement of pods in the cluster, specify the amount of memory required for a container to run. The default memory request is 1.3 Gigabytes. 

Memory usage can be changed by modifying the appropriate value in the ConfigMaps and restarting the containers.
The scanner container is the most likely container to require additional memory -- if it repeatedly fails to scan images due to memory limitations, it may benefit from increased memory resources.  If very large images need to be scanned (larger than 5 GBs), it may be beneficial to increase memory resources for the scanner containers.

Note: If you modify this value, you must restart **all** OpsSight Connector pods.

#### Log Level

The default Log level is _'info'_.  This controls the log messages that are produced by each individual OpsSight container.  

Changing the log level to `debug` and restarting each container will cause them to produce additional logging output, which may help in debugging and understanding the OpsSight workflow.

Note: If you modify this value, you must restart **all** OpsSight Connector pods.

#### Polling Interval

For fast annotation of scanned pods/images, you can change OpsSight's polling interval (i.e. the rate at which the Perceiver components talk to Perceptor).  To do this, modify the `AnnotationIntervalSeconds` parameter to the desired amount (i.e. 5 seconds).
```
{"PerceptorHost": "opssight-core","PerceptorPort": "3001","AnnotationIntervalSeconds": "30","DumpIntervalMinutes": "30","Port": "3002","LogLevel": "info"}
```

Note: If you modify this value, you must restart **all** OpsSight Connector pods.

#### Hub Client Timeout of opssight-core container

The default Hub client timeout to talk with the Hub API is _'5 seconds'_.

This is the amount of time which HTTP requests from opssight-core to the Hub are allowed to take before they are automatically timed-out.  The purpose of this timeout is to prevent slow HTTP requests from overloading the network, opssight-core and the Hub.

In some cases, such as when the Black Duck Hub is not in the same cluster as OpsSight, the network connection between opssight-core and the Hub may be slow, causing requests to take longer.  While we recommend ensuring that the connection is fast, if that is impossible, it may be necessary to increase this timeout.  However, treat this with caution -- increasing the timeout may only exacerbate the problem.

#### Hub Client Timeout of opssight-scanner container

The default Hub client timeout to download the scan client is _'120 seconds'_.

The opssight-scanner containers bootstrap themselves by downloading a scan client from the Hub upon startup.  If they are unable to download a scan client, or are unable to quickly download a scan client, they will crash soon after startup.

This setting controls the amount of time the HTTP request is allowed to take before it is automatically canceled and treated as an error.  This option may be changed by editing the ConfigMap and restarting the opssight-scanner pods.

#### Concurrent scan limit

The default concurrent scan limit is _'7'_.  This controls the maximum number of concurrent scans that OpsSight will perform, in order to prevent the Hub from being overloaded.

If the Hub that OpsSight is using is very performant, this number may be increased.  If the Hub is less performant, it may be necessary to decrease this number so that the Hub will not be overwhelmed.

This option may be changed by editing the ConfigMap and restarting the opssight-core pod.

#### Secured Docker Registry

OpsSight is able to scan images that live in an secured Docker registry. Examples of this would a private Docker registry, or Amazon's Elastic Container Registry (ECR), etc. This registry must be specified in the `opssight` ConfigMap in order to enable it to pull images from the registry.

To enable pulling images from a private registry, set the `PrivateDockerRegistries` value in the `imageFacade` stanza as follows:
```
      "imageFacade": {
        "PrivateDockerRegistries": [{"URL":<<PRIVATE_DOCKER_REGISTRY_URL>>,"User":"<<DOCKER_USER>>","Password":"<<DOCKER_PASSWORD>>"}]
      }
```

