# Introduction

The *Black Duck Operator*, which was introduced in OpsSight 2.1.0, assists in the deployment and management of Black Duck software in cloud-native environments.

The Black Duck Operator is a [Kubernetes Operator](https://coreos.com/blog/introducing-operators.html), which is an application-specific controller that extends the Kubernetes API to create, configure, and manage instances of complex stateful applications on behalf of a Kubernetes user.

The Black Duck Operator leverages CRDs, or [Custom Resource Definitions](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/).  A CRD is an extension of the Kubernetes API, and defines a set of **custom objects** that allows you to access and manipulate structured data via the Kubernetes API.

Operators are designed to bring a cluster into a desired state; the Black Duck Operator is designed to ensure that a Black Duck deployment in a cluster is healthy and operational.  The Black Duck Operator can be used to deploy Black Duck servers, the OpsSight Connector, and other components - like Black Duck Alert.

Because the Black Duck Operator uses CRDs, it makes Black Duck objects "first-class citizens" in your cluster. After installing the Black Duck Operator, you can access Back Duck objects in your cluster with the same commands you would to access other cluster primitives, for example:

kubectl get hubs
kubectl get opssights

(Replace 'kubectl' with 'oc' if using OpenShift.)

The Black Duck Operator runs as a single container in your cluster.

# Installing the Black Duck Operator

The Black Duck Operator is part of the larger 

```
git clone -b release-2.1.x --single-branch https://github.com/blackducksoftware/opssight-connector.git
cd opssight-connector/install/<kube or openshift>
./install.sh blackduck-operator <my-blackduck-reg-key> 2.1.0
```


# Installing Black Duck

You simply can create a Black Duck instance like any other Kubernetes object in your cluster with kubectl create -f .

## Example 1: Create an ephemeral Black Duck instance for prototyping.

Below is an example CRD yaml file for a new, ephemeral Black Duck instance.

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
spec:
  namespace: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
  backupSupport: "No" # Required, possible values are 'Yes', 'No'
  certificateName: default # Required, possible values are 'default', 'manual' or other hub names
  dbPrototype: "empty" # Required, possible values are empty or other hub names
  dockerRegistry: docker.io # Required
  dockerRepo: blackducksoftware # Required
  hubVersion: 5.0.0 # Required
  flavor: small # Required, possible values are 'small', 'medium', 'large' or 'opssight'
  hubType: worker # Required, possible values are 'master' or 'worker'
  #environs: # Optional, if any environment variables to be added/modified in the hub-config configMap
  #- key: "XXXXXXX"
  #  value: "XXXXXXX"
  # possible key's for environment variables are
  # PUBLIC_HUB_WEBSERVER_HOST
  # PUBLIC_HUB_WEBSERVER_PORT
  # HUB_WEBSERVER_PORT
  # IPV4_ONLY
  # HUB_PROXY_NON_PROXY_HOSTS
  # HUB_KB_HOST
  # HUB_PROXY_HOST
  # HUB_PROXY_PORT
  # HUB_PROXY_SCHEME
```


## Example 2: Create a production instance which writes its data to an NFS source periodically for restoration.

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
spec:
  namespace: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
  backupSupport: "Yes" # Required, possible values are 'Yes', 'No'
  backupInterval: "1" # Required only if the Backup support is 'Yes'. It should be integer value
  backupUnit: Minute(s) # Required only if the Backup support is 'Yes'. Possible values are 'Minute(s)', 'Hour(s)', 'Day(s)', 'Week(s)'
  certificateName: default # Required, possible values are 'default', 'manual' or other hub names
  certificate: "" # Required if certificate name is manual
  certificateKey: "" # Required if certificate name is manual
  dbPrototype: "empty" # Required, possible values are empty or other hub names
  dockerRegistry: docker.io # Required
  dockerRepo: blackducksoftware # Required
  hubVersion: 5.0.0 # Required
  flavor: small # Required, possible values are 'small', 'medium', 'large' or 'opssight'
  nfsServer: <<NFS Server>> # Required only if either 'Clone' hub is enabled or 'Backup Support' is enabled with auto provision disabled in storage classes
  pvcClaimSize: 10Gi # Required if the Backup is enabled
  pvcStorageClass: none # Required only if either 'Clone' hub is enabled or 'Backup Support' is enabled. possible values are 'none' if you want to disable auto provision or the name of the storage class in the cluster
  scanType: Custom # Required, if the Backup is enabled. possible values are Artifacts, Images or Custom
  hubType: worker # Required, possible values are 'master' or 'worker'
  #environs: # Optional, if any environment variables to be added/modified in the hub-config configMap
  #- key: "XXXXXXX"
  #  value: "XXXXXXX"
  # possible key's for environment variables are
  # PUBLIC_HUB_WEBSERVER_HOST
  # PUBLIC_HUB_WEBSERVER_PORT
  # HUB_WEBSERVER_PORT
  # IPV4_ONLY
  # HUB_PROXY_NON_PROXY_HOSTS
  # HUB_KB_HOST
  # HUB_PROXY_HOST
  # HUB_PROXY_PORT
  # HUB_PROXY_SCHEME
```

## Example 3: Provision an instance with dynamically provisioned storage, no backups.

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
  hubVersion: 5.0.0
  flavor: small
  pvcClaimSize: 10Gi #
  pvcStorageClass: fast
  scanType: Custom
  hubType: worker
```

## Example 4: Create an OpsSight Installation

```
apiVersion: synopsys.com/v1
kind: OpsSight
metadata:
  clusterName: ""
  name: opssight-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
spec:
  namespace: opssight-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.

  internalRegistries: [] # Optional, add entries only if there are secured registries to be scanned. The format for adding the registry auth is
  #- Url: docker-registry
  #  User: unused
  #  Password: $$$$$
  annotationIntervalSeconds: 30 # Annotation interval in seconds
  dumpIntervalMinutes: 30 # Dump interval in minutes
  hubUser: sysadmin # Black Duck user to login as
  hubPort: 443 # Port to expose for Black Duck service
  hubClientTimeoutPerceptorMilliseconds: 100000 # Hub client timeout in seconds for opssight-core
  hubClientTimeoutScannerSeconds: 600 # Hub client timeout in seconds for opssight-scanner
  concurrentScanLimit: 2 # Max number of concurrent scans per hub
  totalScanLimit: 1000 # Max total number of scans per hub

  # CONTAINER PULL CONFIG
  # These are for defining docker registry and image location and versions
  registry: docker.io # Docker registry to use
  imagePath: blackducksoftware # Docker repository to use
  defaultVersion: "2.1.0-RC" # Required, possible values are OpsSight release versions

  imagePerceiver: false # Enable if using OpenShift (not needed in Kubernetes); default false
  podPerceiver: true  # Enable if there are Pods that need to be scanned; default true
  metrics: true  # Enable for prometheus metrics; default true

  #namespaceFilter: "" # Add the name of the specific namespace to be scanned. By default it will scan all namespaces

  # CPU and memory configurations
  # Should be passed like: e.g. "300m"
  defaultCpu: 300m # CPU configuration for all OpsSight containers
  # Should be passed like: e.g "1300Mi"
  defaultMem: 1300Mi # Memory configuration for all OpsSight containers

  # Log level
  logLevel: info # Log level to use (info, debug, etc.)

  # Environment Variables
  hubuserPasswordEnvVar: PCP_HUBUSERPASSWORD # Default Black Duck password to use

  # Configuration secret
  secretName: blackduck-secret # OpsSight configuration secret
```


More data:


#### Option 2) Learn about OpsSight by deploying it right now, and iterate your deployment into production.so you can evaluate the product and how it fits in with your production needs, and how you need to evolve your configuration.


Just do a few simple replacements to the commands below (i.e. swap out "openshift" with "kube" if your running kubernetes, replace the registration key with your hub registration key), and your off to the races with *the blackduck operator* as well as *the opssight connector*.  Note these directions can also be used to run the *blackduck operator* without running the connector product.
 
```
git clone -b release-2.1.0 --single-branch https://github.com/blackducksoftware/opssight-connector.git
cd opssight-connector/install/openshift
./install.sh blackduck-operator my-blackduck-reg-key 2.1.0
```
After the operator is installed, you can create an opssight installation:
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-
2.1.0/examples/opssight_with_min_parameter.yaml
```
And then, create a blackduck instance:
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.0/examples/hub_no_backup.yaml
```

or 

```
$: oc login https://<your-openshift-cluster>
 
$: git clone -b release-2.1.x --single-branch https://github.com/blackducksoftware/opssight-connector.git
 
$: cd opssight-connector/install/openshift
 
$: install.sh blackduck-operator <your-blackduck-license> 2.1.0
     
$: oc create -f ../../examples/hub_no_backup.yaml
 
$: oc create -f ../../examples/opssight_with_min_parameter.yaml
```
