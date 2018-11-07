## Diagnosing the problem

If you see error messages like these in the logs for a Scanner container:

> time="2018-08-20T14:55:15Z" level=error msg="unable to pull docker image dtr.showcasecloud.us/synopsys/bds-capacity@sha256:014a901c0fa8d1ce26b9457f43b4173d5422e56efb5817d6bcabb7fb54f0e576: unable to pull image dtr.showcasecloud.us/synopsys/bds-capacity@sha256:014a901c0fa8d1ce26b9457f43b4173d5422e56efb5817d6bcabb7fb54f0e576"


Or error messages like these in the logs for an Image facade container:

> time="2018-08-20T15:31:41Z" level=error msg="finished image pull for dtr.showcasecloud.us/synopsys/bds-capacity@sha256:014a901c0fa8d1ce26b9457f43b4173d5422e56efb5817d6bcabb7fb54f0e576 with error docker GET failed: received status != 200 from http://localhost/v1.24/images/dtr.showcasecloud.us%2Fsynopsys%2Fbds-capacity%40sha256%3A014a901c0fa8d1ce26b9457f43b4173d5422e56efb5817d6bcabb7fb54f0e576/get:  500 Internal Server Error"


Then OpsSight is failing to pull certain images.

## Understanding the cause

There are several possible causes:

1. (Kubernetes, Openshift) the image no longer exists at the given URL.  Solution: OpsSight will not be able to pull and scan this image. 

2. (Openshift only) the image lives in the internal docker registry, but the Image Getter configmap is misconfigured.  Solution: fix the Image Getter configmap format to match the following example.

```
{
        "PrivateDockerRegistries": [
                {
                        "Url": "internal.registry:5000",
                        "User": "sysadmin",
                        "Password": "blahblah"
                }
        ],
        "LogLevel": "Debug",
        "CreateImagesOnly": false,
        "Port": 35235
}
```

3. (Kubernetes, OpenShift) The image lives in a different private registry requiring authentication.  Solution: edit the Image Getter configmap to include the login credentials -- see the example above.

