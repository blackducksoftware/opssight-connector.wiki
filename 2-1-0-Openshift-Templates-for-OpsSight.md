Here is an openshift template you can easily use to apply custom hub definitions into opssight looks something like this:

You can apply the "HUB_TYPE" as "small", "medium", "large" easily from the terminal when creatiing new hubs using the *blackduck operator*.

```
apiVersion: v1
kind: Template
metadata:
  name: hub-template
objects:
- apiVersion: synopsys.com/v1
  kind: Hub
  metadata:
    name: changeme
  spec:
    backupInterval: ""
    backupSupport: "No"
    backupUnit: ""
    certificate: ""
    certificateKey: ""
    certificateName: default
    dbPrototype: empty
    dockerRegistry: docker.io
    dockerRepo: blackducksoftware
    environs: []
    flavor: ${HUBTYPE}
    hubType: worker
    hubVersion: 5.0.0
    namespace: changeme
    nfsServer: ""
    pvcClaimSize: ""
    pvcStorageClass: ""
    scanType: ""
parameters:
- description: hubSize
  name: HUBTYPE
```