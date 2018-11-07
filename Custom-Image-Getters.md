## Introduction

The OpsSight Image Getter container, also referred to as the "Image Facade," is responsible for obtaining tar files of Docker images.  This page describes how to replace the standard Image Getter container (the part of the [Perceptor Scanner](https://github.com/blackducksoftware/perceptor-scanner) with custom code. It essentially allows you to create a custom "funnel" of images into OpsSight's scanning queue.

## Motivation for Customization: Eliminating Elevated Privileges

The standard Image Getter container requires access to the node's Docker daemon.  In order to provide this access, the image-getter is given elevated privileges by means of a service account.

In certain situations, it is not desirable to give containers elevated privileges. And more importantly, there may be either more efficient or more flexible mechanisms for image retrieval that can be leveraged when you are aware of the inner workings of your build/image registration system.

To address this, the component that provides OpsSight's scanners with its input (the Image Getter) is easily replaceable, and its behavior can be guided by a few simple REST API calls.

## Replacing the Image Getter

Creating an alternate implementation of the image-getter is simply a matter of implementing the Image Getter's "contract" (i.e., API), wrapping that into a new container, and installing it in place of the standard Image Getter.

The API spec below shows what must be implemented.  If you have questions, contact your Black Duck authorized support representative, or, email opssight-info@synopsys.com.

## REST API

### /pullimage

`/pullimage` is called to tell the Image Getter to obtain a tar file of an image, and to make it accessible at the path `/var/images/<pullspec>.tar`, where `pullspec` is the Docker image's pull spec, except with `/`s replaced by `_`.

The significance of `/var/images` is that it's a shared directory mount which the scanner also has access to; thus, the scanner will be able to read files created by the Image Getter.

Image Getters may be able to pull multiple images simultaneously, or may only be able to pull one image at a time.  If an Image Getter is busy, it should return a 503 HTTP status code.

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

A sample Image Getter that uses a "Container Scraping" process that needs *NO PRIVILEGED ACCESS* is demonstrated [here](https://github.com/blackducksoftware/perceptor-oc-imagefacade).  It was created as a "hack day" project.

It can be used to exemplify:
1. how easy it is to plug in your own Image Getter, and
2. a mode of running OpsSight that has no dependency on privileged containers, or even on Docker itself.

If you want help with ideas, you can contact Black Duck support or file an upstream GitHub issue in the [perceptor-scanner](https://github.com/blackducksoftware/perceptor-scanner) repository.