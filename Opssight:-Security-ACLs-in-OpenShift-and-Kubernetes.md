# What does OpsSight ask for, in Kubernetes and OpenShift, from a security perspective?

OpsSight's core architecture is agnostic to Kubernetes/OpenShift.
When you install it, the components which are running in your cluster will reflect the installation path you choose (for example, if you install the OpenShift version of OpsSight, you will have an 'image-processor' which is specific to, and only meaningful, in an OpenShift environment).

Although these developer documents do not intend to replace the documentation for your cluster manager, since OpsSight is a security product, we will give a fairly thorough treatment of at least two aspects of cloud native security authorization: service accounts and RBAC implementation.

# How are security ACL's granted/utilized by OpsSight in Kubernetes/OpenShift?

In order to understand how OpsSight will be leveraging privileged security ACLs, you must first understand the basic primitives of OpenShift and Kubernetes security.

At the root of both OpenShift, and Kubernetes, is the concept of (1) Service Accounts and (2) RBAC: Role Based Access Control.  

![RBAC Diagram](https://raw.githubusercontent.com/blackducksoftware/opssight-connector/master/docs/images/rbac-eg.jpg)

## How do OpenShift 'policies', which OpsSight grants, map to the equivalent Kubernetes RBAC data model?

An `oc policy` command simply adds a role, or a security context constraint to a particular user type.  In other words, it is a simple mechanism for associating a service account, which ultimately is associated with a pod that runs, to the permissions API calls that are needed.

## Does Kubernetes have an equivalent for the oc policy command which it grants?

Although there has been some work around this, and some clusters may have different higher level RBAC implementations, for Kubernetes, OpsSight simply creates RBAC objects directly, and does not use any higher level tooling to attach service accounts to permissioned API calls.  If you're interested in seeing how higher level security commands can be run in Kubernetes, you can find that information here https://kubernetes.io/docs/concepts/policy/pod-security-policy/.

## How can I fine tune, or modify the permissions and security constraints which OpsSight grants?

When running OpsSight, we intentionally separate the creation of Pods/Replicas/internal ConfigMaps from the installation of service accounts, policies, and RBAC.  This is so that administrators can experiment with different settings, and have transparency into permissions tuning.  The installation scripts for OpsSight are structured as follows:

```
common/
  kube-rbac-sa-init.sh
  oadm-policy-init.sh
  rbac.yaml.sh  
kubernetes/
  install.sh
  image-registry.json
openshift/
  install.sh
  image-registry.json
```

Administrators can thus, before installation, run/modify any of the rbac or policy scripts in a staging environment as needed.  Indeed, if an administrator is customizing OpsSight in any way, for example running a custom image facade, changing or adding a new processor, they may want or need to change the default RBAC constructs that are automatically installed by default.

*Note that Blackduck can't guarantee that OpsSight will work as intended with any arbitrary set of RBAC changes.  If you aren't 100% sure about what you are doing, you should make any such modifications with consultation from Blackduck support*.

## Why are Openshift and Kubernetes security models different if they are built on the same API ?

OpenShift has had administrative utilities available since version 3.0, and its ability to manage fine grained RBAC pre-dates that of Kubernetes'.  The convergence of these API's is a more recent phenomenon.

## Should I know anything about the OpsSight RBAC constructs which might effect my pods in a  "production data center".

- It is notable that OpsSight grants update ACLs to components that interact with the cluster, either using `oc adm policy` or using Kubernetes RBAC roles.  
- The reason this is necessary is that the pods that interact with the cluster need to annotate pods or images which may be running in a privileged security context, anywhere in the cluster. 
- Rest assured OpsSight will never use these `update` ACL's to do anything other then modify the security annotations on the pods or images themselves: It will not change any functional aspects of your pod in any way, so it is completely safe to run OpsSight on any Kubernetes or OpenShift environment, without concern of it changing the performance or any other characteristics of your applications.
- Note: For kubernetes 1.9+ users, you may have to modify the `/opt/jay/opssight-connector-2.0.0/install/common/rbac.yaml.sh` files to use `apiVersion: rbac.authorization.k8s.io/v1`,  instead of `apiVersion: rbac.authorization.k8s.io/v1beta1`.  This will get run when you run the installer.
