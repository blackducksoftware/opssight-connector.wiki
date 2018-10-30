# OpsSight's automation can be effected in highly secure environments, but there are workarounds you can use.

## The operator can't talk across namespaces

In openshift environments that use the `ovs` plugin, or kube clusters with Network Policy's that isolate namespace traffic, your operator may have trouble initializing the postgres database.  To fix this, you can run a command such as: `oc adm pod-network join-projects --to=blackduckhub blackduck-operator`.

## My containers cant be pulled down.

To manage this, you'll need to get the list of all blackduck images in your deployment, and push them to a registry which works and is pullable on your cluster's docker daemons.  Then, you can edit the CRD for hub installations to reflect the correct repositorys, and tags.  And example for gcr.io is below, which you can adopt to your own registry as needed. Note that if your registry is on a custom port, it goes in the DockerRepo field of the CRD yaml below.

1) Pushing blackduck images into your repository

For each image being pulled (consult with blackduck support for a list or grep them out of your replication controllers), you will have to push the image to your registry, for example:

```
docker pull docker.io/blackducksoftware/blackduck-webapp:5.0.0
docker tag  myinternalreg:5000/blackducksoftware/blackduck-webapp:5.0.0 docker.io/blackducksoftware/blackduck-webapp:5.0.0
docker push myinternalreg:5000/blackducksoftware/blackduck-webapp:5.0.0
```
2) When your done, you will need to update the CRD descriptions like so:

```
 dockerRegistry: gcr.io # Required
 dockerRepo: gke-verification/blackducksoftware
 hubVersion: 5.0.0 # Required
```