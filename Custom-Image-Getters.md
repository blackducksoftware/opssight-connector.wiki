## Introduction

This page describes how to replace the standard image getter container (the part of the Perceptor Scanner that extracts tar files from a Docker containers) with custom code. It essentially allows you to create a custom "funnel" of images into OpsSight's scanning queue.

## Background

The standard image-getter container requires access to the node's Docker daemon.  In order to provide this access, the image-getter is given elevated privileges by means of a service account.

However, we recognize that in certain situations, *it is not desirable to give containers elevated privileges*. 
And more importantly, there may be either more efficient or more flexible mechanisms for image retrieval that can be leveraged when one is aware of the inner workings of their build/image registration system.

Thus, the entire component that provides OpsSight's scanners with its input, the image-getter, is easily replaceable, and its behavior can be guided by a few simple REST API calls.

Thus, it is very easy to provide an alternate implementation of the image-getter API, which can be wrapped up into a new container and installed in place of the standard image-getter.

Here's the contract you will need to implement to create an OpsSight compliant image-getter if you want to swap out the existing one.  

As always, don't hesitate to contact Black Duck support for questions on best practices for doing this, if you have any.

## REST API

### /pullimage

`/pullimage` is called to tell the image-getter to obtain a tar file of an image, and to make it accessible at the path `/var/images/<pullspec>.tar`, where `pullspec` is the Docker image's pull spec, except with `/`s replaced by `_`.

The significance of `/var/images` is that it's a shared directory mount which the scanner also has access to; thus, the scanner will be able to read files created by the image-getter.

Image-getters may be able to pull multiple images simultaneously, or may only be able to pull one image at a time.  If an image-getter is busy, it should return a 503 HTTP status code.

Request body: 

```
{
    "PullSpec": "<registry>/<user>/<project>/<imagename>@sha256<sha>"
}
```

### /checkimage

`/checkimage` is called to check whether the image-getter has finished pulling an image, and if so, whether the pull was successful.  Allowed values for `ImageStatus` are:

 - Unknown
 - InProgress
 - Done
 - Error

Request body: 

```
{
    "PullSpec": "<registry>/<user>/<project>/<imagename>@sha256<sha>"
}
```

Response body:

```
{
    "PullSpec": "<registry>/<user>/<project>/<imagename>@sha256<sha>",
    "ImageStatus": "<ImageStatus>"
}
```

## Example

A sample image facade (image getter) that uses a "Container Scraping" process, which needs *NO PRIVILEGED ACCESS*, is demonstrated [here](https://github.com/blackducksoftware/perceptor-oc-imagefacade).  It was created as a "hack day" project.

It can be used to exemplify:
1. How easy it is to plug in your own image facade, and
2. a mode of running OpsSight which has no dependency on privileged containers, or even on docker itself.

We encourage you to come up with your own creative ways of 'feeding' images to OpsSight.  If you want help with ideas, you can contact support or file an upstream github issue in the perceptor-scanner repository.