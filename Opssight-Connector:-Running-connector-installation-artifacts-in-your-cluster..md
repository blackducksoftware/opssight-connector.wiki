## Opssight 2x Images are published and availablbe inside dockerhub

These images are *centos* based, and pullable from dockerhub.

## Opssight 2x Images are published and available inside the red hat container catalogue, and also, can be republished to your internal registries.

Since every cluster has differing policies on how images are pulled, and utilized, we do not provide specific instructions on how to manage your opssight images.  If you need help, consult with blackduck support.

### Below are instructions on how to customize *any* pullable registry.

In a case where you choose to use registries not in dockerhub, you will have to do the following.

- Modify the "image" field in the image-regsitry.json file to match your image name.
- Modify the "tag" field to match your tag name.
- Run OpsSight Connector's installer with the `-c` option, which sets the container's parent registry.  

As an example, if running from Red Hat's container Catalogue, you would use the `-c registry.connect.redhat.com` as a command line option, with image names set like so in your image-registry.json file:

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