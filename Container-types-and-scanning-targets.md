# OpsSight focuses on scanning vulnerabilities for your applications.

In the OpsSight 2.0+ world-view, container images in an openshift or kubernetes cluster come in one of 3 types:

- Application
- Infrastructure
- Rogue

Application images are typically lightly tested or non-verified images for source code that is meant to not providing any networking, disk, orchestration, or container-runtime functionality.

Examples of Application images:

- A MySQL application used as the persistent store for a company's webapp.
- A Zookeeper container which is used for consensus in a batch processing tool for processing offline transaction data.
- A REST API server for a company's shopping cart functionality in one of its applications.

Examples of Infrastructure Images:

- A kube-proxy container which is used to make sure networking on the SDN works for your containers.
- A containerized security tool which runs on every node of your infrastructure, and is baked into the VMs, which checks to see what ports are open.

Examples of Rogue Images: 

- A developer SSH's into a node, to test if their app runs on the cloud native orchestration's docker version, and forgets to kill the container.
- An image is started by a privileged container that is unknown to the overlaying orchestration environment.

# Which images does OpsSight focus on?

OpsSight focuses on *Application* images.  It is assumed that infrastructure images and rogue images may not be (and often *should not* be) pullable through any registry, and should not be pulled down for any reason.

In other words: OpsSight focuses on scanning images which are available through *registries* that are *by default*, pullable by default using the Image SHA.

Workarounds:

## Implement a custom Perceiver

Perceivers are responsible for detecting and report images that need to be scanned.  A custom Perceiver would only need to report the docker image name and SHA of the images to the Perceptor.

A custom perceiver is, in principle, be as simple as a `curl` command using the url of the desired Perceptor and including the Docker image information as the HTTP request body.  For more information on the Perceptor REST API, please refer to [the Perceptor API documentation](https://github.com/blackducksoftware/perceptor/blob/master/api/perceptor-swagger-spec.json).

Note: assuming a standard OpsSight installation with a standard image facade, in addition to the image SHA, enough information will have to be reported to Perceptor to enable a Docker daemon to pull the image.  This includes: registry, user, and project.

If the image will not be located in a registry, please refer to the next section!

## Implement a custom image facade

An image facade is responsible for making 

## Populate repo digest metadata on a case by case basis.

## Systematically triage your un-pullable images, by inspecting the perceptor API.

