# Introduction

Some clusters may be so locked-down that special care must be taken when deploying OpsSight. This document describes common security measures that can affect the deployment of OpsSight, and how to work around these restrictions.

## The operator can't talk across namespaces

In OpenShift environments that use the `ovs` plugin, or Kubernetes clusters with network policies that isolate namespace traffic, your operator may have trouble initializing the postgres database.  To fix this, you can run a command such as:

`oc adm pod-network join-projects --to=blackduckhub blackduck-operator`.

## Black Duck images can't be pulled

To manage this, you'll need to get the list of all Black Duck images in your deployment, and push them to a registry that works and is pullable by your cluster's docker daemons.  Then, you can edit the CRD for Black Duck installations to reflect the correct repositories and tags.  An example for gcr.io is below, which you can adopt to your own registry as needed. Note that if your registry is on a custom port, it goes in the "DockerRepo" field of the CRD YAML, below.

1) Pushing Black Duck images into your repository

For each image being pulled (consult with Black Duck support for a list or grep them out of your replication controllers), you will have to push the image to your registry, for example:

```
docker pull docker.io/blackducksoftware/blackduck-webapp:5.0.0
docker tag  myinternalreg:5000/blackducksoftware/blackduck-webapp:5.0.0 docker.io/blackducksoftware/blackduck-webapp:5.0.0
docker push myinternalreg:5000/blackducksoftware/blackduck-webapp:5.0.0
```
2) When you are done, you will need to update the CRD descriptions in a manner similar to the following:

```
 dockerRegistry: gcr.io # Required
 dockerRepo: gke-verification/blackducksoftware
 hubVersion: 5.0.0 # Required
```