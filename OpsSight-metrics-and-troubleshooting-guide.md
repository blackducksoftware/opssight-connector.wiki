# Metrics overview

## OpsSight provides metrics for every critical process in its scanning 'state-machine'.

Each OpsSight container publishes Prometheus metrics from an HTTP endpoint `/metrics`.  

To federate these metrics, a prometheus master can be used, and for convenience,  the OpsSight installer can be a Prometheus master which scrapes metrics from each OpsSight container.  

This also provides a simplistic, default UI.

### Roll your own UI or alerts on top of OpsSight metrics

*However, advanced users may desire a metrics UI with preset dashboards.  This can be easily layered on top of the prometheus master using a solution such as Grafana.*

If you want to mix and match your own prometheus master, you can easily borrow the configuration in the YAML file that ships with OpsSight for prometheus.

The OpsSight metrics provide a very information-dense view of what is happening in the cluster, in the Hub, and in OpsSight.

# Enabling metrics on OpsSight

You can enable the prometheus metrics master aggregator, which will show you graphs and plots of any arbitrary OpsSight connector status metric, when using the standard OpsSight installer, using the `-M` option upon installation.

If you have already deployed OpsSight without metrics, you can simply add a Prometheus deployment which has a target for each OpsSight container.

# Accessing metrics

Kubernetes:

```
kubectl expose service prometheus --name=prometheus-metrics --port=9090 --target-port=9090 --type=LoadBalancer -n blackduck-opssight
```

OpenShift:

 - create a route to the `prometheus` service in the `blackduck-opssight` namespace

Visiting this URL in your browser will load a barebones, default Prometheus UI.

# Troubleshooting

Metrics are a great help in finding and triaging issues.

For example, let's imagine that your OpsSight is temporarily unable to talk to your hub.  How do you figure out what that problem is?

Here's a really useful metric -- try pulling it up in the Prometheus UI using `perceptor_core_status_gauge`.  It will tell you whether anything is getting processed, and whether there are errors (and if so, where).

![perceptor core](https://github.com/blackducksoftware/opssight-connector/blob/master/docs/images/perceptor_core.png)

Notice how the number of images scanned has flatlined for several hours.  This means that no images are getting scanned.  But what is causing this?  We can see that scans are being started, and the scan client is successfully finishing, so where is the error coming from?

The perceptor_core_http_hub_requests metric shows whether or not the OpsSight-Core is able to talk to the hub.  

![hub errors](https://github.com/blackducksoftware/opssight-connector/blob/master/docs/images/hub_errors.png)

As you can see in the image, at some point, the number of HTTP errors between the core and the Hub rapidly increases.  Later, the number levels off as connectivity between the core and the Hub is restored.

During this period, OpsSight is unable to scan any images, because it relies on the Hub for scanning.

## Further useful metrics

OpsSight includes lots of useful metrics -- feel free to play around and experiment with them!  Try adding new images and pods to your cluster while watching the metrics.

Also check for metrics whose names include `http` and `error` -- these can give a good idea of problem areas.