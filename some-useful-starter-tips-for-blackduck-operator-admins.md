# WIP

## Hub 
**How can I count how many total instances of blackduck are running ?**
```
kubectl get hubs --namespace <namespace>
```
**How do I get a list of containers in my blackduck instance ?**
```
for i in `kubectl get pods -o jsonpath="{.items[*].spec.containers[*].name}"`; do echo $i; done
```
**How do i tell what containers in my blackduck instance are healthy ?**
```
kubectl get pods --field-selector=status.phase=Running
```
**How do i tell what services are running for a given blackduck instance?**
```
oc get services --namespace <namespace>
```
**How can i find out how many times a container has restarted ?**
```
Kkubectl get pods 
```

**How can i restart a container for a particular hub ?**

```
kubectl delete pod ...
```

- `kubectl get pods -n halshub -o yaml | grep image | grep -v Pull` quick and dirty print images for the hub you deployed.

- `kubectl get pods -o yaml -n halshub` show if any containers are pending (use `kubectl describe <pod> -n halshub` afterwards to see why it wont schedule)

- I need to delete a hub, and dont want to wait for the operator `kubectl delete hub halshub ; kubectl delete ns halshub`.  Dont worry if the web ui takes a while to notice its been deleted , it will get there.

## opssight


