

# How to use metrics

Each OpsSight container publishes Prometheus metrics from an HTTP endpoint `/metrics`.  The OpsSight installer can be used to deploy an additional container, a Prometheus master which scrapes metrics from each OpsSight container.  This also provides a simplistic, default UI.  However, advanced users may desire a metrics UI with preset dashboards.  This can be easily layered on top of the prometheus master using a solution such as Grafana.

The OpsSight metrics provide a very information-dense view of what is happening in the cluster, in the hub, and in OpsSight.