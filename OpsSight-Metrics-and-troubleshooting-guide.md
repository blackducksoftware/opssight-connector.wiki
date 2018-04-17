
# Metrics overview

Each OpsSight container publishes Prometheus metrics from an HTTP endpoint `/metrics`.  The OpsSight installer can be used to deploy an additional container, a Prometheus master which scrapes metrics from each OpsSight container.  This also provides a simplistic, default UI.  However, advanced users may desire a metrics UI with preset dashboards.  This can be easily layered on top of the prometheus master using a solution such as Grafana.

The OpsSight metrics provide a very information-dense view of what is happening in the cluster, in the hub, and in OpsSight.

# Accessing metrics

Kubernetes:

```
kubectl expose service prometheus --name=prometheus-metrics --port=9090 --target-port=9090 --type=LoadBalancer -n blackduck-opssight
```

OpenShift:

 - create a route to the `prometheus` service in the `blackduck-opssight` namespace

Visiting this URL in your browser will load a barebones, default Prometheus UI.

# Key metrics

`perceptor_core_status_gauge`

