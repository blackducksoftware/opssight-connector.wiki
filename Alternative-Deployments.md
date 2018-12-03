# OpsSight's container portfolio can be deployed in many ways.

In addition to changing your image facade, you can also scale OpsSight using different models.

## Scannerless

If you want to create a work queue without actually scanning, as a reporting mechanism or simply as a way to 'mock' OpsSight functionality for experimentation / educational purposes, you can easily do so by reducing the replica count of opssite-scanner pods to zero.  In this case, you can see the work that is queued up by accessing it over the Perceptor REST API, or curling from the `/model` endpoint of your Perceptor container.

## Different horizontal scaling patterns

The *perceptor-scanner* component is the only component which needs to be scaled.  In particular, you can deploy the scanner in many different ways.

- As a Deployment
- As a ReplicationController
- As a DaemonSet

Note that the throughput of scanning on your cluster is *completely unaffected* by how you create pods.  The only thing that matters is that at least one scanner pod is running, somewhere on your cluster.

If you still feel like you *want* to use an alternate deployment other than the one your current version of OpsSight supports, contact Black Duck Support and we can work with you to prescribe an alternate deployment that meets your organization's needs.

Note that in any case, OpsSight has only been tested with up to 50 concurrent scans enabled.  We'd encourage you to push it to higher limits, but you'll want a *very* performant Black Duck instance in order to support such a high scanning throughput.