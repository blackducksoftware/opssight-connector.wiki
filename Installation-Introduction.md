## Introduction

This page describes how to install the OpsSight Connector in your cluster.

## Prerequisites

Please ensure that you have met the following prerequisites before continuing with the OpsSight Connector installation.

### Cluster Requirements

The OpsSight Connector supports only Kubernetes and Red Hat OpenShift.  The prerequisites for each cluster type are given, below.

Note: To determine whether your cluster's implementation is "conformant", consider using the [Heptio Sonobuoy Scanner](https://scanner.heptio.com/).

Note: To determine whether your cluster's version is supported, check out the OpsSight Connector [[Release Notes]].

#### Kubernetes

To install the OpsSight Connector in a Kubernetes cluster, you must have:
- a supported, conformant Kubernetes cluster
- a correctly-configured `kubectl` client that is able to talk to the cluster with administrator credentials
- a user with `cluster-admin` rights (the ability to create ClusterRoleBinding objects) in the namespace you are installing OpsSight in
  
  Note: For Kubernetes 1.9+ users, you may have to modify the `install/common/rbac.yaml.sh` files to use `apiVersion: rbac.authorization.k8s.io/v1`, instead of `apiVersion: rbac.authorization.k8s.io/v1beta1`, since v1beta1 APIs may not work in certain newer clusters.

#### OpenShift

To install the OpsSight Connector in an OpenShift cluster, you must have:
- a supported, conformant OpenShift cluster
- a correctly-configured `oc` client that is able to talk to the cluster with administrator credentials
- a user with the `cluster admin` role
  
  An example of how to add this role to an existing user would be:
  `oc login -u system:admin oc adm policy add-cluster-role-to-user cluster-admin [cluster-admin user]`

### Other Requirements

To function, the OpsSight Connector requires a **Black Duck instance**, and an associated **Black Duck license key**.

You can *install* the OpsSight Connector before your Black Duck instance is operational, but the OpsSight Connector won't be functional until it discovers a Black Duck instance to connect to.

## Installation Procedure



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