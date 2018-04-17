The OpsSight image-getter, also referred to as the image-facade, abstracts the acquisition of a container's contents from the process of scanning that container, such that this implementation can easily be replaced by another component which suits your organizations needs.

# REST API

## /checkimage

Request body: 

```
{
    "PullSpec": "<registry>/<user>/<project>/<imagename>@sha256<sha>"
}
```

## /pullimage

Request body: 

```
{
    "PullSpec": "<registry>/<user>/<project>/<imagename>@sha256<sha>"
}
```

Response:

```
{
	"PullSpec": "<registry>/<user>/<project>/<imagename>@sha256<sha>",
	"ImageStatus": "<ImageStatus>"
}
```



