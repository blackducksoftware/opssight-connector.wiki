# Who are you and why should we care ?

- We are the Cloud Native team @ Blackduck
- Creators of https://github.com/blackducksoftware/perceptor (the upstream of 
https://github.com/blackducksoftware/opssight-connector/ ).
- Our team includes core kubernetes and openshift contributors, we have alot of experience crafting not only kubernetes itself, but also building out applications that scale on kubernetes.
- Day job: Responsible for the cloud native deployment models for blackduck’s SAAS, operator frameworks, cloud native installation models, and cloud native alliances.
- P.S. WE'RE HIRING.

## What we’re doing here today..

### Re: Open source, kubernetes stuff

- @jayunit100 (jay@apache.org) , @mfenwick100 (mfenwick100@gmail.com)

### Interested in opssight, perceptor, blackduck's cloud native offerings ?

- jvyas@synopsys.com, mfenwick@synopsys.com

## Jay's talk: Threat modelling in Kubernetes.

FIRST ESTABLISH A BASELINE.  The biggest barrier to entry for security is that it slows down development work.  Establishing a conformance test baseline will ensure that your cluster actually works, run it continuously (using sonubuoy).  If you're interested in learning more about the kubernetes e2e tests, reach out to the community directly @ https://github.com/cncf/k8s-conformance.


### Cluster Heath

Heptio's Sonubouy (E2E controller)
- [sig-storage] EmptyDir volumes should support (non-root,0666,default) [NodeConformance] [Conformance]
- [sig-apps] ReplicationController should serve a basic image on each replica with a public image [Conformance]
- [sig-storage] Projected should be consumable from pods in volume with defaultMode set [NodeConformance] [Conformance]
- [sig-storage] EmptyDir volumes should support (root,0666,default) [NodeConformance] [Conformance]
- [k8s.io] Variable Expansion should allow composing env vars into new env vars [NodeConformance] [Conformance]
- [sig-network] Proxy version v1 should proxy through a service and a pod [Conformance]
- [sig-storage] ConfigMap should be consumable in multiple volumes in the same pod [NodeConformance] [Conformance]
- [sig-network] Networking Granular Checks: Pods should function for intra-pod communication: udp [NodeConformance] [Conformance]
- [sig-storage] Secrets should be consumable from pods in volume as non-root with defaultMode and fsGroup set [NodeConformance] [Conformance]

### Threat Models

- Malicious external hacker : kube api, kubelet api, etcd api, api server impersonation.
- Malicious Container: exec, sql injection, struts, 
- ETCD comprimised
- *Comprimised Container*

Example of how a threat model (like struts) manifests in a kube cluster: Malform a header sending a request to struts. Open a shell up.
### Okay, so what, I’m in a container, I can't see the host though - can I ? And even if so, I can’t get out of the container and see the host or other containers, can I?

#### Compromise secrets….
`find / | grep -v secret` -> gives a hint of where secrets are. You’ve not got password or other secrets necessary to access internal resources.
#### Use those compromised secrets...
`env`
There’s now have a likelihood you may have gotten the IP addresses, users, database names that correspond to that secret.

#### Use the Downward API to cat cluster metadata out of the container.
Once you’re inside a container, you have access to the mounted kubernetes API.
```
spec.nodeName - the node’s name
status.hostIP - the node’s IP
metadata.name - the pod’s name
metadata.namespace - the pod’s namespace
status.podIP - the pod’s IP address
spec.serviceAccountName - the pod’s service account name
metadata.uid - the pod’s UID
metadata.labels['<KEY>'] - the value of the pod’s label <KEY> (for example, metadata.labels['mylabel']); available in Kubernetes 1.9+
metadata.annotations['<KEY>'] - the value of the pod’s annotation <KEY> (for example, metadata.annotations['myannotation']); available in Kubernetes 1.9+
DOS other pods in the cluster
```

#### What other weird things can you do? 

If you can compromise the HOST IP address, you might be able to probe other ports, other hosts, and find open node ports.  These may not be protected as closely as your External IP addresses which go through your cloud gateway.  Once you have your IP, you can easily poke around at other IPs in the same subnet.
Hosts are typically on the same subnet:

#### "Example's" from a real cluster:

- 10.128.0.57:48112
- 10.128.0.38:58931

Both exposed to the world, but their loadbalancer is protected.

##### Moral of the story : Don't rely on your LB for protection.

### Remove shells from your containers !!!

Shipping secure containers ~ OpsSight example ~ Upstream Centos+/bin/sh vs. Downstream, no shells.

### Check on ClusterRoles : Are they necessary?

ClusterRoles often, by definition are giving pods (dangerous) administrative capabilities.


## Demo (jay) of vulnerability simulation.

https://github.com/blackducksoftware/cloudnative-wopr

# Matt's talk: Perceptor + OpsSight Connector: Solution to the malicious/insecure container problem.

[Here are the slides](https://github.com/blackducksoftware/opssight-connector/blob/8ced6f559c8378bcb932d67ba5222f11a3aaa94b/docs/presentations/Perceptor.pdf).