

# OpsSight 2.1.0 Features the Blackduck Operator, and is completely CRD driven

The *blackduck operator*, uses Custom Resource Defintions (CRDs) to define hub, opssight, alert, and any other applications that you want to run in your cloud native environment.

This page describes, in detail, the various blackduck components that you'll need to install OpsSight (also known as blackduck for containers), or blackduck itself (formerly known as the hub), and blackduck alert.

# Installing Blackduck (i.e. the Hub)

The blackduck Hub is defined entirely in a CRD, an example of which is below.  Once you have started the `blackduck-operator`, you simply can create a "hub" like any other kubernetes object  in your cluster.

## Example 1: Create an ephemeral hub for prototyping.

Example of how to install a new Hub, ephemeral hub instance.

```
cat << EOF | kubectl create -f - 
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test
spec:
  namespace: hub-test
  backupSupport: "No" # Turning this off allows you to make a completely ephemeral hub.
  certificate: ""
  certificateKey: ""
  certificateName: default
  dbPrototype: "empty" # You can clone a new hub from an old one.  Put the dbPrototype as the namespace to resurrect an old hub.
  dockerRegistry: docker.io
  dockerRepo: blackducksoftware
  flavor: small
  hubVersion: 4.8.1
  instanceName: ""
  scanType: Custom
  hubType: worker
EOF
```


## Example 2: Create a production hub which writes its data to an NFS source periodically for restoration.

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test
spec:
  namespace: hub-test
  backupInterval: "24"
  backupSupport: "Yes"
  backupUnit: Hour(s) # Backup every 24 hours
  certificate: ""
  certificateKey: ""
  certificateName: default
  dbPrototype: "empty"
  dockerRegistry: docker.io
  dockerRepo: blackducksoftware
  flavor: small
  hubVersion: 4.8.1
  instanceName: ""
  nfsServer: 36.123.123.123 # IP Address of the NFS Share where your backing things up to.
  pvcClaimSize: 10Gi #
  pvcStorageClass: none # disable dynamic provisioning, because we have NFS backups. 
  scanType: Custom
  hubType: worker
```

## Example 3: Provision a hub with dynamically provisioned storage, no backups.

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test
spec:
  namespace: hub-test
  backupInterval: "24"
  backupSupport: "Yes"
  backupUnit: Hour(s)
  certificate: ""
  certificateKey: ""
  certificateName: default
  dbPrototype: "empty"
  dockerRegistry: docker.io
  dockerRepo: blackducksoftware
  flavor: small
  hubVersion: 4.8.1
  instanceName: ""
  pvcClaimSize: 10Gi #
  pvcStorageClass: fast
  scanType: Custom
  hubType: worker
```

## Example 4: Create an OpsSight Installation

```
cat << EOF | kubectl create -f - 
apiVersion: synopsys.com/v1
kind: OpsSight
metadata:
  clusterName: ""
  name: opssight-test
spec:
  namespace: opssight-test
  # CONTAINER CONFIGS
  # These are sed replaced into the config maps for the containers.
  perceptorPort: 3001
  perceiverPort: 3002
  scannerPort: 3003
  imageFacadePort: 3004
  skyfirePort: 3005
  internalRegistries: []
  annotationIntervalSeconds: 30
  dumpIntervalMinutes: 30
  hubUser: sysadmin
  hubPort: 443
  hubUserPassword: blackduck
  hubClientTimeoutPerceptorMilliseconds: 100000
  hubClientTimeoutScannerSeconds: 600
  concurrentScanLimit: 2
  totalScanLimit: 1000
  checkForStalledScansPauseHours: 999999
  stalledScanClientTimeoutHours: 999999
  modelMetricsPauseSeconds: 15
  unknownImagePauseMilliseconds: 15000

  # CONTAINER PULL CONFIG
  # These are for defining docker registry and image location and versions
  registry: gcr.io
  imagePath: gke-verification/blackducksoftware
  # Default version will override the corresponding image version
  defaultVersion: ""

  perceptorImageName: perceptor
  scannerImageName: perceptor-scanner
  podPerceiverImageName: pod-perceiver
  imagePerceiverImageName: image-perceiver
  imageFacadeImageName: perceptor-imagefacade
  skyfireImageName: skyfire

  perceptorImageVersion: master
  scannerImageVersion: master
  perceiverImageVersion: master
  imageFacadeImageVersion: master
  skyfireImageVersion: master

  imagePerceiver: false
  podPerceiver: true
  metrics: true
  perceptorSkyfire: false

  # CPU and memory configurations
  # Should be passed like: e.g. "300m"
  defaultCpu: 300m
  # Should be passed like: e.g "1300Mi"
  defaultMem: 1300Mi

  # Log level
  logLevel: debug

  # Environment Variables
  hubuserPasswordEnvVar: PCP_HUBUSERPASSWORD

  # Configuration secret
  secretName: blackduck-secret
  useMockMode: false
```
