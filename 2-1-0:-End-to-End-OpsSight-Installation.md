# Configuring the OpsSight Connector for hub.

The OpsSight connector in 2.1.0 loadbalances scans to different hubs.

This page assumes you've successfully deployed the *blackduck operator* on your cluster.

Once you have the operator, its very easy to install opssight, you simply deploy the connector, and then start to deploy hubs (as many as you want, over time).

## Run OpsSight from scratch !

### Install the OpSSight connector.

Follow the directions to create a [CRD for OpsSight Connector](https://github.com/blackducksoftware/opssight-connector/wiki/2-1-0-CRDs-for-Blackduck-operator#example-4-create-an-opssight-installation)

Once your opssight installation is running, you'll need to start giving it a few hubs to scan against.

## Now, install a hub as a worker

You can follow the directions [to create a CRD for an ephemeral hub](https://github.com/blackducksoftware/opssight-connector/wiki/2-1-0-CRDs-for-Blackduck-operator#example-1-create-an-ephemeral-hub-for-prototyping).  Make sure to set `hubType: worker`, so that OpsSight is made aware of this hub as a scanning target.

### Expose services as needed.

Prometheus, Perceptor, and the web ui (in alpha testing now) can all be exposed for local access using `kubectl port-forward`.  Expose them as needed to access your hub, your opssight metrics, or the web ui for spinning up new hubs.

## Maintainance mode: Installing more hubs over time.

Your hub will run out of capacity (soon if you have a large cluster)!  You'll want to continue monitoring your hubs, and spinning new ones up over time.  You can work with blackduck support to come up with an automation solution or do planning around how often you should create new hubs / delete old hubs to save cluster resources.

In a typical production data center, you may see containers being revved at a fast rate, so often times having lots of hubs that are continually 'rolled over' will give you a tight SLA you can rely on for being able to rapidly detect vulnerabilites and triage them.
