# OpsSight is designed to accomodate different funnels for images into its workqueue.

The OpsSight image-getter container, also referred to as the image-facade, is responsible for obtaining tar files of docker images.

The standard image-getter container requires access to the node's Docker daemon.  In order to provide this access, the image-getter is given elevated privileges by means of a service account.

However, we recognize that in certain situations, *it is not desirable to give containers elevated privileges*. 
And more importantly, there may be either more efficient or more flexible mechanisms for image retrieval which can be leveraged when one is aware of the inner workings of their build / image registration system.

Thus, the entire component which provides OpsSight's scanners with its input, the image-getter, is easily replaceable, and its behaviour can be guided by a few simple REST API calls.

Thus, it is very easy to provide an alternate implementation of the image-getter API, which can be wrapped up into a new container and installed in place of the standard image-getter.

Here's the contract you will need to implement to create an OpsSight compliant image-getter if you want to swap out the existing one.  

As always, don't hesitate to contact blackduck support for questions on best practices for doing this, if you have any.

# REST API

## /pullimage

`/pullimage` is called to tell the image-getter to obtain a tar file of an image, and to make it accessible at the path `/var/images/<pullspec>.tar`, where `pullspec` is the Docker image's pull spec, except with `/`s replaced by `_`.

The significance of `/var/images` is that it's a shared directory mount with the scanner also has access to; thus, the scanner will be able to read files created by the image-getter.

Image-getters may be able to pull multiple images simultaneously, or may only be able to pull one image at a time.  If an image-getter is busy, it should return a 503 HTTP status code.

Request body: 

```
{
    "PullSpec": "<registry>/<user>/<project>/<imagename>@sha256<sha>"
}
```

## /checkimage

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

