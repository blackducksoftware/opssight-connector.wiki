Once you have the OpsSight Connector up and running, it should automatically start scanning containers.

## Viewing OpsSight Data

You can of course view the results of OpsSight scans using the Black Duck user interface. You can inspect pod modifications made by OpsSight, using `kubectl` or `oc` (with namespace modifiers as needed), with commands like:

```kubectl get pod <pod name> -o yaml -n <namespace>```

or

```oc get pod <pod name> -o yaml -n <namespace>```

In particular, you will find that once a pod has been scanned, there will be annotations for its vulnerabilities, for example:

```
$ kubectl get pod echoer-0 -n my-namespace -o yaml
apiVersion: v1
kind: Pod
metadata:
  annotations:
    image0: gcr.io.gke-verification.blackducksoftware.echoer
    image0.overall-status: NOT_IN_VIOLATION
    image0.policy-violations: "0"
    image0.project-endpoint: https://basehuburl/api/projects/a06cea37-6599-4d18-8e39-296645266a23/versions/64c4ab76-5642-4f7b-a248-1049cc9f4504/components
    image0.scanner-version: 4.4.2
    image0.server-version: 4.4.2
    image0.vulnerabilities: "21"
    pod.overall-status: NOT_IN_VIOLATION
    pod.policy-violations: "0"
    pod.scanner-version: 4.4.2
    pod.server-version: 4.4.2
    pod.vulnerabilities: "21"
  creationTimestamp: 2018-03-27T18:08:23Z
  generateName: echoer-0-54d6864c4-
  labels:
    image0: gcr.io.gke-verification.blackducksoftware.echoer
    image0.overall-status: NOT_IN_VIOLATION
    image0.policy-violations: "0"
    image0.vulnerabilities: "21"
    pod-template-hash: "108242070"
    pod.overall-status: NOT_IN_VIOLATION
    pod.policy-violations: "0"
    pod.vulnerabilities: "21"
    run: echoer-0
```

## Acting on OpsSight Data

Make sure you have a threat remediation policy in place.  Black Duck Support can help you with some ideas; talk to your administrators as well.  From time to time, you'll also want to check on the status and health of the OpsSight product by looking at the metrics being produced.  If you're in a pinch and you feel like a container is unhealthy, you can restart it, but you shouldn't really need to do this very often at all.  If you feel like you something is off, contact support.