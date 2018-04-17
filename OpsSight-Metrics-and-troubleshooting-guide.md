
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

# Troubleshooting

[`perceptor_core_status_gauge`](https://github.com/blackducksoftware/opssight-connector/blob/master/docs/images/perceptor_core.png) ![perceptor core](https://github.com/blackducksoftware/opssight-connector/blob/master/docs/images/perceptor_core.png) is a really useful metric -- pull it up in the Prometheus UI.  It will tell you whether anything is getting processed, and whether there are errors (and if so, where).

Also check for metrics whose names include `http` and `error` -- these can give a good idea of problem areas.

[The perceptor_core_http_hub_requests metric](https://github.com/blackducksoftware/opssight-connector/blob/master/docs/images/hub_errors.png) shows whether or not the OpsSight-Core is able to talk to the hub.  As you can see in the image, at some point, the number of HTTP errors between the core and the Hub rapidly increases.  Later, the number levels off as connectivity between the core and the Hub is restored.

