# WIP

## Hub 


- `kubectl get pods -n halshub -o yaml | grep image | grep -v Pull` quick and dirty print images for the hub you deployed.

- `kubectl get pods -o yaml -n halshub` show if any containers are pending (use `kubectl describe <pod> -n halshub` afterwards to see why it wont schedule)

- I need to delete a hub, and dont want to wait for the operator `kubectl delete hub halshub ; kubectl delete ns halshub`.  Dont worry if the web ui takes a while to notice its been deleted , it will get there.

## opssight


