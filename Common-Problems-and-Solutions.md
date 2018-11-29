## Problem

Image processor gives the following error:

```
ERROR: logging before flag.Parse: E1129 10:02:10.019552       1 reflector.go:205] github.com/blackducksoftware/opssight-connector/vendor/github.com/blackducksoftware/perceivers/pkg/controller/image_controller.go:110: Failed to list *v1.Image: images.image.openshift.io is forbidden: User "system:serviceaccount:opssight:opssight-processor" cannot list images.image.openshift.io at the cluster scope: User "system:serviceaccount:opssight:opssight-processor" cannot list all images.image.openshift.io in the cluster
```

#### Explanation

opssight-image-processor cluster role and cluster role bindings need to be created correctly.  To see the bindings, use commands like these

```
oc get clusterrole opssight-image-processor -o yaml >> opssight-processor.yaml
oc get clusterrolebinding opssight-image-processor -o yaml >> opssight-processor.yaml
oc get rc opssight-image-processor -o yaml >> opssight-processor.yaml
oc get clusterrole opssight-pod-processor -o yaml >> opssight-processor.yaml
oc get clusterrolebinding opssight-pod-processor -o yaml >> opssight-processor.yaml
oc get rc opssight-pod-processor -o yaml >> opssight-processor.yaml
oc get scc privileged -o yaml >> opssight-processor.yaml
oc get sa opssight-processor -o yaml >> opssight-processor.yaml
```

#### Solution

clusterrolebinding had an incorrect namespace in its yaml. Change that and it should work.

## Problem

Many timeouts are indicated in the error logs (for the Perceptor container), related to projects and other api-calls.

#### Explanation

If your Black Duck instance is either busy, slow, or undergoing a period of slowness due to KB dependencies, you might see errors like this:

```
time="2018-04-16T17:48:01Z" level=error msg="Error getting HTTP Response: Get https://35.192.210.92/api/projects/a1206acc-6792-4717-80f6-b9c37f46c891/versions/eefacf48-a003-4d21-b5b7-8dc0cf0222c7/risk-profile: net/http: request canceled (Client.Timeout exceeded while awaiting headers)."
time="2018-04-16T17:48:01Z" level=error msg="Error trying to retrieve a project version risk profile: Get https://35.192.210.92/api/projects/a1206acc-6792-4717-80f6-b9c37f46c891/versions/eefacf48-a003-4d21-b5b7-8dc0cf0222c7/risk-profile: net/http: request canceled (Client.Timeout exceeded while awaiting headers)."
time="2018-04-16T17:48:01Z" level=error msg="error fetching project version risk profile: Get https://35.192.210.92/api/projects/a1206acc-6792-4717-80f6-b9c37f46c891/versions/eefacf48-a003-4d21-b5b7-8dc0cf0222c7/risk-profile: net/http: request canceled (Client.Timeout exceeded while awaiting headers)"
time="2018-04-16T17:48:01Z" level=error msg="error checking hub for completed scan for sha ddc1fe8358087d56a2c7c421c6b3cbbf770f05162471e0cb4b62875105821573: Get https://35.192.210.92/api/projects/a1206acc-6792-4717-80f6-b9c37f46c891/versions/eefacf48-a003-4d21-b5b7-8dc0cf0222c7/risk-profile: net/http: request canceled (Client.Timeout exceeded while awaiting headers)"e2d681b6e3b7e8eedf2fbb288c3e6587db6fd2b7a4aa55dd3a8ab032094dfa8c: Get https://35.192.210.92/api/projects/f66cab69-64e5-4250-8425-09674f0d779a/versions/c940c92e-e85b-486d-b4c9-6ef733665095/risk-profile: net/http: request canceled 
```

These errors are not indicative of OpsSight failures _per se_, as long as progress is being made. But if you continue to see timeouts in the logs of your opssight-core container, you can `curl http://opssight-perceptor:3001/metrics`, which shows a "ScanStatusComplete" value that is increasing over time.

#### Solution

If, for several minutes, you see no scan status completed, do the following:

 - Ensure your Black Duck postgres server is performing well, and has at least 16GB of memory and 4 cores
 - Ensure your webapp has at least 32GB of memory and 4 cores
 - Restart your Black Duck webapp. Then restart your perceptor, perceiver containers

## Problem

An image cannot be pulled by the standard image-getter container.

#### Explanation

Some images (for example, mirror pods), maybe fundamentally impossible to pull, or find, in a long enough running cluster.  This may be because an image has no pullable registry, OpsSight is not capable of pulling from the images registry, or the registry itself is down. 

#### Solution

Restarting your opssight-core and opssight-image-processor or opssight-pod-processor components will refresh data based on running images, and scans that have occurred in the Hub.  This will clear out any ghost-images which aren't running, or aren't available. 