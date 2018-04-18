Note that this is a very advanced scenario.  Only users very well versed in Kubernetes or Openshift should attempt to modify the scheduling of OpsSight scanners.  This doc page thus does not go into the details of all the necessary kubernetes concepts (such as affinity scheduling and node labelling), as its assumed these are well understood by advanced users.

Also note that, although this document exemplifies how to use scheduling primitives to modify the acquisition of images from special registries, you could use the exact same approach to schedule privileged containers or perceiver pods in special areas, if you have other, similar data center constraints about "where" things are run.

# Openshift and Kubernetes environments can be carved up into different Fiefdoms.

The addition of taints and tolerations to the cloud native API landscape has allowed individual organizations to modify the locations where certain containers may or may not run.  In doing so, this also may effect what registries certain pods may or may not be able to pull images from, or where certain types of containers may run.

# Modifying OpsSight Scheduling Primitives

Lets consider a scenario, wherein:

- You have 3 different zones in your data center.
- You know that, in order to successfully pull all the images you're running, you need one scanner running in each of the three zones.
- Depending on what zone a scanner is running in, it will possibly need different registry authorization information sent to it.

In order to satisfy this scenario, you'll need to modify three items from the stock installation.

For each 'zone', you'll need to:

- Create a new scanner deployment, by using kubectl or oc to copy the existing deployment, i.e. `kubectl get deployment opssight-scanner --export -o=yaml > my-zone-scanner.yml`. 

- Edit the deployment file created above, to use scheduler primitives that lands it on one of your nodes, as follows:  For example, if you have a node 'mynode.dmz.k8s.130', you'll want to run `kubectl label nodes mynode.dmz.k8s.130 my.pds.opssightnode= true`.

And then set node affinity in your PodSpec for the image getter (also known as ImageFacade), using an example such as this:

```
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: "my.pds.opssightnode"
            operator: In
            values: ["true"]
```

- After this is done, you'll want to *edit* the *name* of the config map that your scanner is using, and then create this configmap, based on the default opssight scanner's configmap.  Once you change the name of the configmap being used, your pod should (eventually) be rebooted.  It should then be running (1) on a node in the my.pds.opssightnode collection, with (2) special registry credentials if they are needed.

Note that the OpsSight stock installer doesn't support these custom topologies, so you'll need to maintain this custom scanner deployment on your own.  However, the good news, is that perceptor and your perceivers will readily be able to consume the scan results for these images, so there are no other changes you will need to make in order to support complex registry topologies.

