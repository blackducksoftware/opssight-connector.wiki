# This is an R&D page, these features are not yet supported in OpsSight, but are available as prototypes if your interested.

## OpsSight 3.x will scale horizontally to cover upwards of 10,000 Images.

A typical openshift cluster may have 50,000 or more images, if we estimate that it is reasonable to have 500 to 1000 nodes, each having 50 or more images.  Even at the lower end (50 nodes, 50 pods per node), we rapidly approach 5000 images, which can cover several terabytes of scan data.

I/O levels for an OpsSight loaded database may look like this when running in production:

![](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/hub-io-load.png)

## OpsSight 3.x will use an ephemeral but resilient storage model.

Scanning 1000s of containers is disk I/O intensive.  It also is very demanding on the postgres database that OpsSight's hub relies on.

In order to accomodate this, OpsSight 3.0 will horizontally scale hub instances, and manage its scanning SLA by renewing storage and performance expectations continually, rather then vertically scaling the Hub's resource requirements. 

## How much load do we have ? 

This can be visualized with our vulnerability simulator.  The bottom vulnerability chart represents performance when you have multiple hubs in place.

![](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/simulation-of-load.png)


## Whats the cost of multiple hubs?

Roughly the same, normalized to performance:

![](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/horizontal-scale.png)

![](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/hub-infracost.png)

