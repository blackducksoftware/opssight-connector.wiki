## Introduction

This page describes how to install the OpsSight solution in your cluster.

Note: The "OpsSight solution" in this case refers to the combination of the **Synopsys Operator**, the **OpsSight Connector**, and the **Black Duck** server. 

## Cluster Prerequisites

OpsSight supports only **Kubernetes** and **Red Hat OpenShift**.  The prerequisites for each cluster type are given, below.

Note: To determine whether your cluster's version is supported, check out the OpsSight Connector [[Release Notes]].

Note: If you have questions about whether your cluster's implementation is "conformant", consider using the [Heptio Sonobuoy Scanner](https://scanner.heptio.com/).

#### Kubernetes

To install the OpsSight solution in a Kubernetes cluster, you must have:
- a supported, conformant Kubernetes cluster
- a correctly-configured `kubectl` client that is able to talk to the cluster with administrator credentials
- a user with `cluster-admin` rights (the ability to create ClusterRoleBinding objects) in the namespace you are installing OpsSight in
  
  Note: For Kubernetes 1.9+ users, you may have to modify the `install/common/rbac.yaml.sh` files to use `apiVersion: rbac.authorization.k8s.io/v1`, instead of `apiVersion: rbac.authorization.k8s.io/v1beta1`, since v1beta1 APIs may not work in certain newer clusters.

#### OpenShift

To install the OpsSight solution in an OpenShift cluster, you must have:
- a supported, conformant OpenShift cluster
- a correctly-configured `oc` client that is able to talk to the cluster with administrator credentials
- a user with the `cluster admin` role
  
  An example of how to add this role to an existing user would be:

  `oc login -u system:admin`

  `oc adm policy add-cluster-role-to-user cluster-admin [cluster-admin user]`

## Installation Procedure

There are only three steps to getting OpsSight installed in a fresh cluster:
1. Install the Synopsys Operator
1. Install the OpsSight Connector
1. Install a Black Duck server

Each step is described, below.

Note: Before you begin any of the above steps, ensure that you have a Black Duck license key. 

#### Synopsys Operator

The [Synopsys Operator](https://github.com/blackducksoftware/synopsys-operator) assists in the deployment and management of Black Duck software in cloud-native environments. Once the Operator is installed, you can leverage it to easily install the OpsSight Connector and the Black Duck server.

To learn more about the Synopsys Operator, go to the [Synopsys Operator wiki](https://github.com/blackducksoftware/synopsys-operator/wiki).

To install the Synopsys Operator, go to the [Synopsys Operator Installation Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Installation-Guide).

#### OpsSight Connector

Note: Although the OpsSight Connector requires a Black Duck instance, you can install the OpsSight Connector before your Black Duck instance is operational. In this case, the OpsSight Connector will complete successfully but won't be functional until it discovers a Black Duck instance to connect to.

#### Black Duck Server


