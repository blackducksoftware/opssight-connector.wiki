# OpsSight release builds are available every night!

If you want a downstream release of OpsSight, they are readily available every night.

This page will explain how to test a release candidate of OpsSight.

If you are truly adventurous, you can also test upstream releases, but that is out of the scope of this document (see the table of contents for references on how to get involved in upstream if you want to).

# Acquiring, and testing, a release candidate

Release candidates for the OpsSight connector are automatically deployed nightly.  These may not contain all of the latest perceptor features, and are only updated in the source tree every few days (eventually, we hope to completely automate the flow of upstream->downstream bits, stay tuned).

In any case, if you follow the installation instructions, you can grab any release candidate by making sure that the image tags (json) file in your install tree ends in `-RC`.

For example, to test the 2.0.0-RC tagged images, you would make your image-registry.json file look like so:

```
$ cat image-registry.json
{
  "pod": [
    {
      "name": "pod-perceiver",
      "image": "opssight-pod-processor",
      "tag": "2.0.0-RC"
    },
    {
      "name": "perceptor",
      "image": "opssight-core",
      "tag": "2.0.0-RC"
    },
    {
      "name": "perceptor-imagefacade",
      "image": "opssight-image-getter",
      "tag": "2.0.0-RC"
    },
    {
      "name": "perceptor-scanner",
      "image": "opssight-scanner",
      "tag": "2.0.0-RC"
    },
    {
      "name": "perceptor-protoform",
      "image": "opssight-deployer",
      "tag": "2.0.0-RC"
    }
  ]
}
```

Note that for releases, you don't want to run an RC, but rather "latest", or a frozen version (i.e. 2.0.0).   Thus, this page really targets the developer community, our engineering partners, and QA.  End users should work with blackduck support to make sure that they are always running the images which have been thoroughly tested and recommended in the current release cycle, and this generally means *not* running RC images in production.

# Automation of release candidate

The automation of the release candidate will follow the below process

![OpsSight Connector automation](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/OpsSight-Connect-Automation.png)