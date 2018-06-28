## Docker Hub

OpsSight 2.x images are published and available inside Docker Hub.  These images are based on *centos* and scratch.

## Red Hat Container Catalog

OpsSight 2.x images are published and available inside the Red Hat Container Catalog. These images are based on *RHEL* and scratch.

We will soon be providing documentation on how to install the OpsSight Connector from the Red Hat Container Catalog into an OpenShift cluster that uses Docker (as opposed to CRI-O).  Please check back for updates.

### Below are instructions on how to customize *any* pullable registry.

In a case where you choose to use registries not in Docker Hub, you will have to do the following.

- Modify the "image" field in the image-regsitry.json file to match your image name.
- Modify the "tag" field to match your tag name.
- Run OpsSight Connector's installer with the `-c` option, which sets the container's parent registry.  

As an example, if running from Red Hat's Container Catalog, you would use the `-c registry.connect.redhat.com` as a command line option, with image names set as follows in your image-registry.json file:

```
{
  "pod": [
    {
      "name": "pod-perceiver",
      "image": "opssight-pod-processor-v2",
      "tag": "2.0.1-1"
    },
    ...
  ]

}
```