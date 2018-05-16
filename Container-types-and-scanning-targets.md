# OpsSight focuses on scanning vulnerabilities for your applications

In the OpsSight 2.0+ worldview, container images in an OpenShift or Kubernetes cluster come in one of 3 types:

- Application
- Infrastructure
- Rogue

## Application Images

Application images are typically lightly tested or non-verified images for source code that are meant not to providing any networking, disk, orchestration, or container-runtime functionality.

Examples of Application images:

- A MySQL application used as the persistent store for a company's webapp.
- A Zookeeper container which is used for consensus in a batch processing tool for processing offline transaction data.
- A REST API server for a company's shopping cart functionality in one of its applications.

## Infrastructure Images

Examples of Infrastructure Images:

- A kube-proxy container which is used to make sure networking on the SDN works for your containers.
- A containerized security tool which runs on every node of your infrastructure, and is baked into the VMs, which checks to see what ports are open.

## Rogue Images

Examples of Rogue Images: 

- A developer SSH's into a node, to test if their app runs on the cloud native orchestration's docker version, and forgets to kill the container.
- An image is started by a privileged container that is unknown to the overlaying orchestration environment.

# Which images does OpsSight focus on?

OpsSight focuses on *Application* images.  It is assumed that infrastructure images and rogue images may not be (and often *should not* be) pullable through any registry, and should not be pulled down for any reason.

In other words: OpsSight focuses on scanning images that are available through *registries* that are *by default*, pullable by default using the image SHA.

Workarounds:

## Implement a custom Perceiver

Perceivers are responsible for detecting and reporting images that need to be scanned.  A custom Perceiver would only need to report the Docker image name and SHA of the images to the Perceptor.

A custom perceiver is, in principle, as simple as a `curl` command using the URL of the desired Perceptor and including the Docker image information as the HTTP request body.  For more information on the Perceptor REST API, please refer to [the Perceptor API documentation](https://github.com/blackducksoftware/perceptor/blob/master/api/perceptor-swagger-spec.json).

Note: Assuming a standard OpsSight installation with a standard image facade, in addition to the image SHA, enough information will have to be reported to Perceptor to enable a Docker daemon to pull the image.  This includes: registry, user, and project.

If the image will not be located in a registry, please refer to the next section!

## Implement a custom image facade

An image facade is responsible for making images available for scanning -- check [this page](https://github.com/blackducksoftware/opssight-connector/wiki/Opssight-Images) for more details on how exactly to build a custom image facade.

When implementing a custom Perceiver to report special images to Perceptor, a custom image facade can also be implemented to obtain tar files of those images without having to resort to pulling from an accessible Docker registry.  The custom image facade could:

 - copy files from a location outside the cluster
 - copy files compiled into itself
 - be scheduled to run on specific nodes, the docker daemons of which are known to have images of interest
 - be run as a DaemonSet to provide access to all docker daemons in the cluster

## Populate repo digest metadata on a case by case basis.

Images that are not handled by a standard OpsSight installation can handled by a slightly augmented OpsSight installation.  See the "Implement a Custom Perceiver" section above.

## Systematically triage your un-pullable images, by inspecting the perceptor API.

This information may be accessed from the Perceptor REST API at the `/model` path.  POSTing to this endpoint returns a JSON document that contains every image which has been reported to Perceptor, and its current status.    Using a tool such as `jq` or the JSON library of a general-purpose programming language, the desired images can be extracted.