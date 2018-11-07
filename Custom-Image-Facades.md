# OpsSight is designed to accommodate different funnels for images into its work queue

The OpsSight Image Getter container, also referred to as the "Image Facade," is responsible for obtaining tar files of Docker images.

The standard Image Getter container requires access to the node's Docker daemon.  In order to provide this access, the Image Getter is given elevated privileges by means of a service account.

We recognize that in certain situations, *it is not desirable to give containers elevated privileges*. 
And more importantly, there may be either more efficient or more flexible mechanisms for image retrieval that can be leveraged when you is aware of the inner workings of your build / image registration system.

Thus, the entire component that provides OpsSight's scanners with their input, the Image Getter, is easily replaceable, and its behavior can be guided by a few simple REST API calls.

It is very easy to provide an alternate implementation of the Image Getter API, which can be wrapped up into a new container and installed in place of the standard Image Getter.

The following section describes the contract you will need to implement to create an OpsSight-compliant Image Getter if you want to swap out the existing one.  

As always, don't hesitate to contact Black Duck support for questions on best practices, if you have any.

# REST API

## /pullimage

`/pullimage` is called to tell the Image Getter to obtain a tar file of an image, and to make it accessible at the path `/var/images/<pullspec>.tar`, where `pullspec` is the Docker image's pull spec, except with `/`s replaced by `_`.

The significance of `/var/images` is that it's a shared directory mount which the scanner also has access to; thus, the scanner will be able to read files created by the Image Getter.

Image Getters may be able to pull multiple images simultaneously, or may only be able to pull one image at a time.  If an Image Getter is busy, it should return a 503 HTTP status code.

Request body: 

```
{
    "PullSpec": "<registry>/<user>/<project>/<imagename>@sha256<sha>"
}
```

## /checkimage

`/checkimage` is called to check whether the Image Getter has finished pulling an image, and if so, whether the pull was successful.  Allowed values for `ImageStatus` are:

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

