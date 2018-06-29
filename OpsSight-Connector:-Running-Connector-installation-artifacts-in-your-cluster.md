## Docker Hub

OpsSight 2.x images are published and available inside Docker Hub.  These images are based on *centos* and scratch.

## Red Hat Container Catalog

OpsSight 2.x images are published and available inside the Red Hat Container Catalog. These images are based on *RHEL* and scratch.

### Below are the instructions on how to install the OpsSight connector using Red Hat container catalog images

- Docker login to Red Hat container registry
  ```
  docker login -u <<RED_HAT_CUSTOMER_PORTAL_USER_ID>> registry.connect.redhat.com
  ```
  The above command will prompt for the password. Provide the password and hit enter and make sure that Login Succeeded message prints in the console

- Docker pull OpsSight connector images
- Create the namespace blackducksoftware
- Docker tag to OpenShift internal registry
- Docker push to OpenShift internal registry
- Modify the "image" field in the image-regsitry.json file to add "-v2" on every images
- Modify the "tag" field to match your tag name
- Run OpsSight Connector's installer with the `-c` option, which sets the container's parent registry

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