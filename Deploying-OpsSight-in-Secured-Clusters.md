# Introduction

Some clusters may be so locked-down that special care must be taken when deploying OpsSight. This document describes common security measures that can affect the deployment of OpsSight, and how to work around these restrictions.

## The operator can't talk across namespaces

In OpenShift environments that use the `ovs` plugin, or Kubernetes clusters with network policies that isolate namespace traffic, your operator may have trouble initializing the postgres database.  To fix this, you can run a command such as:

`oc adm pod-network join-projects --to=blackduckhub blackduck-operator`.