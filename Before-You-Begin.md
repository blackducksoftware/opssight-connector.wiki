## Introduction

Before you get started with OpsSight, familiarizing yourself with the basics of Kubernetes/OpenShift and Black Duck is recommended. The following provides a few good links for basic information.

## Kubernetes and OpenShift

Throughout this guide, it is assumed that Kubernetes users know the basics of how to use [`kubectl`](https://kubernetes.io/docs/reference/kubectl/overview/) and that Openshift users know the basics of how to use [`oc`](https://docs.openshift.com/enterprise/3.0/cli_reference/get_started_cli.html) to do basic cluster operations.

For example, anyone running Opssight should be able to do activities such as:

- Switching namespaces
- Running, deleting pods
- Creating, editing config maps

This guide will not explain the usage of the *oc* or *kubectl* commands, so please familiarize yourselves with the basics of kubernetes, or openshift, before attempting to use OpsSight.

If you need help finding resources, you can contact Blackduck support, and we can provide you with a demonstration of Kuberenetes in the context of OpsSight with our support staff.

For Kubernetes internals, we suggest the following resources:

- https://kubernetes.io/docs/getting-started-guides/minikube/
- https://github.com/kelseyhightower/kubernetes-the-hard-way

## Black Duck

You need to be aware of the basics of blackduck's flagship product for scanning software for open source vulnerabilities.