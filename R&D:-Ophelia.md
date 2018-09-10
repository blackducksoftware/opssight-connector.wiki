# Perceptor: The Ophelia project.

Ophelia is a code name for OpsSight's R&D project around layer-based scanning.

*Why scan layers rather than images?*

Layers give you an immediate way to 'triage' vulnerabilities, while also giving you a way to *reuse* scan data. For example, a typical docker image might have 3 layers.

As an example of what a powerful, and efficient approach to scanning this can be, observe the *scan sizes* for images in the below screenshot.  The base layers can be *reused* easily, and are the largest scans of all.

i.e. 
![](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/ophellia.png)

## *How do you get individual layers from an image?*

Running `docker save` on the whole image for that container, would thus give you something like this:

```
x 728e6d0afe9ecd70f9ec676aa37f9d2d4c896a4a7614ccc6197d21e8181065d5/
x 728e6d0afe9ecd70f9ec676aa37f9d2d4c896a4a7614ccc6197d21e8181065d5/VERSION
x 728e6d0afe9ecd70f9ec676aa37f9d2d4c896a4a7614ccc6197d21e8181065d5/json
x 728e6d0afe9ecd70f9ec676aa37f9d2d4c896a4a7614ccc6197d21e8181065d5/layer.tar
x c1c8c3564d89f1d4a9efdb86d321300169b01b83e4e312cb74c323e053155caf.json
x edacecb44f7100d76d78050a1d3810ed4ea0c743ecfe9d1882b22711195a98d8/
x edacecb44f7100d76d78050a1d3810ed4ea0c743ecfe9d1882b22711195a98d8/VERSION
x edacecb44f7100d76d78050a1d3810ed4ea0c743ecfe9d1882b22711195a98d8/json
x edacecb44f7100d76d78050a1d3810ed4ea0c743ecfe9d1882b22711195a98d8/layer.tar
x f0084b36db470ab604f95043309f9793b24d3fb6a5ddbebd0fbbf057699952e4/
x f0084b36db470ab604f95043309f9793b24d3fb6a5ddbebd0fbbf057699952e4/VERSION
x f0084b36db470ab604f95043309f9793b24d3fb6a5ddbebd0fbbf057699952e4/json
x f0084b36db470ab604f95043309f9793b24d3fb6a5ddbebd0fbbf057699952e4/layer.tar
x manifest.json
x repositories
```

Diving into one of these layers, for example `f0084b36db470ab604f95043309f9793b24d3fb6a5ddbebd0fbbf057699952e4`, we can see that it shows that its *parent* is `edacecb44f7100d76d78050a1d3810ed4ea0c743ecfe9d1882b22711195a98d8`. 

Thus, we can build a provenance of all vulnerabilities, which tells us (1) which vulnerabilities are in which layer and (2) which vulnerabilities are at the 'lowest' layers of the image.

## *Status*

The Ophelia branch in the upstream perceptor project was successfully tested on a cluster of 65 nodes, and demonstrated a 50% performance improvement in terms of data reduction, while also demonstrating layers across different containers were easily browsable in Blackduck's OpsSight product.  Interestingly, many scans took a matter of seconds, because many layers are less then 4KB in size in a production data center.

## Dragons !

Watch out.  Scanning layer by layer might give false positives, unfortunately.  This is a current area of research for us - is there a way to 'negate' a vulnerability, which is *constant time* ?  If so , ophellia would be a productionable solution for instant consumption in OpsSight.

## Results

See [here](https://github.com/blackducksoftware/opssight-connector/tree/da2808ac85c6fbf69e384362a80f4f36b100377f/docs/ophelia)!

## *Future*

In the future, OpsSight may offer a 'light' version, which provides custom perceptor / perceiver mashups based on Ophelia, or other unique approaches to scanning vulnerability data.  

Contact us if you're interested in prototyping or using a layer-based scan queue in your Blackduck related workflows !

## UPDATES

A proposal for an infinite scan queue which supports layer based triaging of vulnerabilities in parallel with traditional hub vulnerabilities is proposed below, as a "first pass" at layer integration for cloud native OpsSight users.

![](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/ophellia4x.png)

In particular, the use of a s3 compatible object store combined with perceptors ability to load balance and queue 10000's of images, allows for an asynchronous, easily recoverable 'layer view' of vulnerability information.  Since layers are inherently immutable, a rollup can be placed (i.e. inside the object store itself), of vulnerabilities by SHA, making the "ophellia hub" an ephemeral artifact used only for triage. 

