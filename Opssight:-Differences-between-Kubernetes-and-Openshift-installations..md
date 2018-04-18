# How does OpsSight behave differently on Kubernetes, vs. Openshift ?

OpsSight's core architecture is agnostic to Kubernetes / openshift.
When you install it, the components which are running in your cluster will reflect the installation path you choose (for example, if you install the Openshift version of OpsSight, you will have an 'image-perceiver' which is specific to, and only meaningful, in an Openshift environment.

# What do I need to know about Kubernetes, or Openshift, to use OpsSight?

Throughout this guide, it is assumed that kubernetes users know the basics of how to use `kubectl` and that Openshift users know the basics of how to use `oc` to do basic cluster operations.

For example, anyone running Opssight should be able to do activities such as:

- Switching namespaces
- Running, deleting pods
- Creating, editing config maps

# How are security ACL's granted/utilized by OpsSight in Kubernetes/Openshift ?

In order to understand how OpsSight will be leveraging privileged security ACLs, you must first understand the basic primitives of Openshift and Kubernetes security.

At the root of both OpenShift, and Kubernetes, is the concept of (1) Service Accounts and (2) RBAC: Role Based Access Control.  

![RBAC Diagram](https://raw.githubusercontent.com/blackducksoftware/opssight-connector/master/docs/images/rbac-eg.jpg)

## Why are Openshift and Kubernetes security models different if they are built on the same API ?

OpenShift has had administrative utilities available since version 3.0, and its ability to manage fine grained RBAC pre-dates that of kubernetes.  The convergence of these API's is a more recent phenomenon.

 