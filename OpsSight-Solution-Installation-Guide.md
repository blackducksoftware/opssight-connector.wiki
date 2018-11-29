## Introduction

This page describes how to install an entire OpsSight _solution_ in your cluster.

Note: The "OpsSight solution" in this case refers to the combination of the [**Synopsys Operator**](https://github.com/blackducksoftware/synopsys-operator), the **OpsSight Connector**, and the **Black Duck** server. 

## Cluster Requirements

OpsSight supports only **Kubernetes** and **Red Hat OpenShift**.  The requirements for each cluster type are given, below.

To install the OpsSight solution in a Kubernetes or OpenShift cluster, you must have:
- A supported, conformant Kubernetes or OpenShift cluster

  - To determine whether your cluster's version is supported, check out the OpsSight Connector [[Release Notes]].

  - If you have questions about whether your cluster's implementation is "conformant", consider using the [Heptio Sonobuoy Scanner](https://scanner.heptio.com/).

- A correctly-configured `kubectl` or `oc` client that is able to talk to the cluster with administrator credentials

- The only container runtime supported by the OpsSight solution is **Docker**.  At this time, the CRI-O container runtime is not supported. If you would like to use CRI-O, please contact opssight-info@synopsys.com. 

- For Kubernetes users: A user with `cluster-admin` rights (the ability to create ClusterRoleBinding objects) in the namespace you are installing OpsSight in
  
  Note: For Kubernetes 1.9+ users, you may have to modify the `install/common/rbac.yaml.sh` files to use `apiVersion: rbac.authorization.k8s.io/v1`, instead of `apiVersion: rbac.authorization.k8s.io/v1beta1`, since v1beta1 APIs may not work in certain newer clusters.

- For OpenShift users: A user with the `cluster admin` role
  
  An example of how to add this role to an existing user would be:

  ```
  oc login -u system:admin
  oc adm policy add-cluster-role-to-user cluster-admin [cluster-admin user]
  ```

## Other Requirements

Currently, OpsSight does not support [CRI-O](http://cri-o.io/). OpsSight requires Docker to function. If you have questions about this requirement, send an email to opssight-info@synopsys.com.

## Installation Procedure

There are only three steps to getting OpsSight installed in a fresh cluster:
1. Install the Synopsys Operator
1. Install the OpsSight Connector
1. Install a Black Duck server

Each step is described, below.

Note: Before you begin any of the above steps, ensure that you have a Black Duck license key. 

#### #1 - Installing Synopsys Operator

[Synopsys Operator](https://github.com/blackducksoftware/synopsys-operator) assists in the deployment and management of Synopsys software in cloud-native environments. (To learn more about the Synopsys Operator, go to the [Synopsys Operator wiki](https://github.com/blackducksoftware/synopsys-operator/wiki).)

To install Synopsys Operator, follow the instructions in the [Synopsys Operator Installation Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Installation-Guide).

#### #2 - Installing OpsSight Connector

To install OpsSight Connector, follow the instructions in the [[OpsSight Connector Installation Guide]].

Note: Although the OpsSight Connector requires a Black Duck instance, you can install the OpsSight Connector before your Black Duck instance is operational. Once Black Duck is installed with Synopsys Operator, OpsSight Connector will discover the Black Duck instance and connect to it.

Note: If you want to install OpsSight Connector directly from the Red Hat Container Catalog, see this page: [[Installing OpsSight Connector from the Red Hat Container Catalog]].

#### #3 - Installing Black Duck

To install Black Duck, follow the instructions in the [[Black Duck Installation Guide]].

Note: If you prefer to install Black Duck without using Synopsys Operator, see [[Installing Black Duck without the Operator]].
