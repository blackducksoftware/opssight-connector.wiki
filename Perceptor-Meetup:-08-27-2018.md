# Who we are

The Cloud Native team @ Blackduck
Creators of https://github.com/blackducksoftware/perceptor (the upstream of 
https://github.com/blackducksoftware/opssight-connector/ ).
Ex Red Hat : Core kubernetes and openshift contributors.
Responsible for the cloud native deployment models for blackduck’s SAAS, operator frameworks, cloud native installation models, and cloud native alliances.

P.S. WE'RE HIRING.

# What we’re doing here today

## Re: Open source, kubernetes stuff

- @jayunit100 (jay@apache.org) , @mfennwick100 (mfennwick100@gmail.com)

## Interested in opssight, perceptor, blackduck's cloud native offerings ?

- jvyas@synopsys.com, mfennwick@syonpsys.com

# Kubernetes introduction
## Cluster Heath
## Kubernetes E2E tests
## Threat Models

- Malicious external hacker : kube api, kubelet api, etcd api, api server impersonation.
- Malicious Container: exec, sql injection, struts, 
- ETCD comprimised
- *Comprimised Container*

Example of how a threat model (like struts) manifests in a kube cluster: Malform a header sending a request to struts. Open a shell up.
### Okay, so what, I’m in a container, I cant see the host though - can I ? And even if so, I can’t get out of the container and see the host or other containers, can I?

#### Comprimise secrets….
`find / | grep -v secret` -> gives a hint of where secrets are. You’ve not got password or other secrets necessary to access internal resources.
#### Use those comprimised secrets...
`env`
There’s now have a likliehood you may have gotten the IP addresses, users, database names that correspond to that secret.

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

If you can comprimise the HOST IP address, you might be able to probe other ports, other hosts, and find open node ports.  These may not be protected as closely as your External IP addresses which go through your cloud gateway.  Once you have your IP, you can easily poke around at other IPs in the same subnet.
Hosts are typically on the same subnet:

#### "Example's" from a real cluster:

- 10.128.0.57:48112
- 10.128.0.38:58931

Both exposed to the world, but their loadbalancer is protected.

##### Moral of the story : Don't rely on your LB for protection.

## Remove shells from your containers !!!

Shipping secure containers ~ OpsSight example ~ Upstream Centos+/bin/sh vs. Downstream, no shells.

