# 2.1.0

## New features

 - CRD-based deployment

 - Federator container

 - OpsSight scans against multiple Hubs

## Bugfixes

 - priority queue starvation
   - to test: start OpsSight, then run:

```
$ kubectl create ns my-test-ns
# creates a pod from an image that doesn't exist
$ kubectl run test-pod --image=gcr.io/gke-verification/blackducksoftware/this-image-doesnt-exist:latest
-n mf-test-ns
# wait a while
# watch the priority in the model
```

 - image parse error leading to incorrect project, version name in Hub
   - to test: start OpsSight, then run:

```
$ kubectl create ns my-test-ns
$ kubectl run test-pod --image=gcr.io/gke-verification/blackducksoftware/perceptor@sha256:e8e536b9880830369eb295d80630f6441d23582ce1dbc746e6e69c772066999e -n mf-test-ns
```

## Miscellaneous

 - Namespace scanning filter: scans pods in specific namespaces
   - to test:

1. when installing OpsSight, set the `NamespaceFilter` key in the protoform config map to `scanme=true`
2. add `scanme=true` to the desired namespace objects

```
$ kubectl label ns my-fave-ns scanme=true
```

