## Introduction

Before you get started with OpsSight, familiarizing yourself with the basics of Kubernetes/OpenShift and Black Duck is recommended. The following provides a few good links for basic information.

## Kubernetes and OpenShift

Throughout this guide, it is assumed that Kubernetes users know the basics of how to use [`kubectl`](https://kubernetes.io/docs/reference/kubectl/overview/) and that OpenShift users know the basics of how to use [`oc`](https://docs.openshift.com/enterprise/3.0/cli_reference/get_started_cli.html) to do basic cluster operations.

For example, anyone running OpsSight should be able to the following activities:
- Switching namespaces
- Running, deleting pods
- Creating, editing config maps

This guide will not explain the usage of the *oc* or *kubectl* commands, so please familiarize yourselves with the basics of Kubernetes, or OpenShift, before attempting to use OpsSight. For Kubernetes internals, we suggest the following resources:

- https://kubernetes.io/docs/getting-started-guides/minikube/
- https://github.com/kelseyhightower/kubernetes-the-hard-way

If you need help finding resources, you can contact Black Duck by Synopsys support or you can contact opssight-info@synopsys.com.

## Black Duck

OpsSight relies on one or more running instance of Black Duck.  Your Black Duck server is the "brain" that processes scanning information, and determines container content and vulnerabilities. If you are unfamiliar with the Black Duck offering, check out the online offerings [here](https://www.blackducksoftware.com/services/training/online-training).