# Perceptor

The Perceptor container manages the OpsSight data model: what has been detected, what has been scanned, what still needs to be scanned, what vulnerabilities were detected.  It is the integration point between the Perceivers, Scanners, and Hub.  It manages the core logic and features such as hub throttling and error recovery.

Perceptor thinks in terms of docker images, which are uniquely identified by shas.  The atomic unit of work in OpsSight is a docker image: it is what's scanned by the scanners and recorded in the hub.  Since kubernetes pods consist of one or more containers, each of which refer to a docker image, each image can be scanned and combined annotations produced for the pod.  However, the fundamental unit of scanning -- an image -- is unchanged.

# Perceivers

Perceivers are responsible for:

 - threat identification
 - threat handling

There are two stock perceivers: the pod perceiver (Kubernetes and OpenShift), and the image perceiver (OpenShift only).  The pod perceiver identifies existing and new pods, and reports them and all the containers they are running to perceptor, whereas the image perceiver identifies existing and new image streams in OpenShift environments.

Later, after the docker images have been scanned by the hub, the perceivers request scan results from perceptor and use those results to annotate and label the image and pod objects in OpenShift/Kubernetes.

# Scanner

The stock scanner pod consists of two containers:

 - the OpsSight-scanner
 - the ImageFacade

The opssight-scanner container is basically a wrapper around the Black Duck scan client.  It also coordinates communication with perceptor and requests new scan jobs, and farms out work to ImageFacade.  

ImageFacade is responsible for getting access to images as .tar files, and making them available to the scanner container.  It does this by using the local docker daemon to export images, and saves them to a shared mount that the scanner is also able to access.  

Because the stock ImageFacade requires access to the node's Docker daemon, it requires privileged access.  However, if allowing containers privileged access is not desired or not permitted, the stock ImageFacade may be easily replaced by an alternate implementation which does not require privileged access, without affecting the rest of the OpsSight solution.

# How to set up

OpsSight depends on there already being:

 - a Kubernetes or OpenShift cluster, and a correctly-configured `kubectl` or `oc` client (respectively) which is able to talk to the cluster
 - a performant Black Duck Hub instance, which is 

# How to use metrics

Each OpsSight container publishes Prometheus metrics from an HTTP endpoint `/metrics`.  The OpsSight installer can be used to deploy an additional container, a Prometheus master which scrapes metrics from each OpsSight container.  This also provides a simplistic, default UI.  However, advanced users may desire a metrics UI with preset dashboards.  This can be easily layered on top of the prometheus master using a solution such as Grafana.

The OpsSight metrics provide a very information-dense view of what is happening in the cluster, in the hub, and in OpsSight.