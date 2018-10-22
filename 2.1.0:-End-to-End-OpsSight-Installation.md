# Configuring the OpsSight Connector

The OpsSight connector in 2.1.0 load-balances scans to different Black Duck instances.

This page assumes you've successfully deployed the *blackduck operator* on your cluster. If you haven't, please follow the instructions [here](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight-Quick-Start-Guide#1-black-duck-operator).

Once you have the operator it's very easy to install OpsSight: You simply deploy the Connector and then start to deploy Black Duck instances (as many as you want, over time).

## Running OpsSight from scratch

### Install the OpsSight Connector

Follow the directions to create a [CRD for OpsSight Connector](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-CRDs-for-the-Black-Duck-Operator#example-4-create-an-opssight-installation)

Once your OpsSight installation is running, you'll need to start giving it a few Black Duck instances to scan against.

## Now, install a Black Duck worker instance

You can follow the directions [to create a CRD for an ephemeral Black Duck instance](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-CRDs-for-the-Black-Duck-Operator#example-1-create-an-ephemeral-black-duck-instance-for-prototyping).  Make sure to set `hubType: worker`, so that OpsSight is made aware of this instance as a scanning target.

### Expose services as needed.

Prometheus, Perceptor, and the web ui (in alpha testing now) can all be exposed for local access using `kubectl port-forward`.  Expose them as needed to access Black Duck, your OpsSight metrics, or the web ui for spinning up new instances.

## Maintenance mode: Installing more Black Duck instances over time.

Your Black Duck instance will run out of capacity (soon if you have a large cluster)!  You'll want to continue monitoring your instance, and spinning new ones up over time.  You can work with Black Duck support to come up with an automation solution or do planning around how often you should create new instances / delete old instances to save cluster resources.

In a typical production data center you may see containers being revved at a fast rate, so oftentimes having lots of instances that are continually 'rolled over' will give you a tight SLA you can rely on for being able to rapidly detect vulnerabilities and triage them.
