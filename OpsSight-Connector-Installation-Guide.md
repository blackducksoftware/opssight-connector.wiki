## Introduction

This page describes how to install **OpsSight Connector** using **[Synopsys Operator](https://github.com/blackducksoftware/synopsys-operator/wiki)**.

Note: If you would prefer to install the OpsSight Connector from the Red Hat Container catalog, see [[Installing OpsSight Connector from the Red Hat Container Catalog]].

## Prerequisites

If you do not already have Synopsys Operator installed, go to the [Synopsys Operator Installation Guide](https://github.com/blackducksoftware/synopsys-operator/wiki/Installation-Guide) and follow the instructions to install it.


## OpsSight Connector Installation Instructions

#### Overview

Once Synopsys Operator is installed, installing the OpsSight Connector is simply a matter of creating a small configuration file and then running the appropriate "create" command using either kubectl or oc (for Kubernetes and OpenShift, respectively).

#### Instructions

```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.0/examples/opssight_with_min_parameter.yaml
```

Note that step 3 can be done with Ephemeral or durable Black Duck instances.  For a very quick start, just use an ephemeral Black Duck instance.  Otherwise, skip to the *Setting up permanent Black Duck instances* section.



# Below is relevant but needs work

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



# all of the following is old, but make sure anything still relevant is captured somewhere.



# Installation Process

The OpsSight Connector has a simple installation process that collects information up front and then deploys a pod to the OpenShift or Kubernetes cluster that will bootstrap the OpsSight Connector.

# Prerequisites

 - a Kubernetes or OpenShift cluster
 - a correctly-configured `kubectl` or `oc` client (respectively) which is able to talk to the cluster with administrator credentials
 - a performant Black Duck Hub instance that is accessible from the cluster.  Details on how to install an "OpsSight compliant" Hub are [here](https://github.com/blackducksoftware/opssight-connector/tree/master/install/hub)
 - a User with the '**Cluster Admin**' **Role** (OpenShift only)
 -- An example of how to add this Role to an existing user would be:
    `oc login -u system:admin oc adm policy add-cluster-role-to-user cluster-admin [cluster-admin user]`
 - a user with the ability to create ClusteRoleBinding objects, in the namespace you are installing OpsSight in, which have `cluster-admin` rights (Kubernetes only)  
 -- Note that this means, for Kubernetes 1.9+ users, you may have to modify the `install/common/rbac.yaml.sh` files to use `apiVersion: rbac.authorization.k8s.io/v1`,  instead of `apiVersion: rbac.authorization.k8s.io/v1beta1`, since v1beta1 APIs may not work in certain newer clusters.

OpsSight has an interactive installer that is self explanatory to run.

Note: Deploying a Prometheus metrics master is highly recommended, but totally optional.  It's a great way to learn about OpsSight as well as to learn about your Black Duck Hub's performance.

The first step to install OpsSight Connector is to clone the repository from GitHub.

git clone https://github.com/blackducksoftware/opssight-connector

Inside the opssight-connector repository is an install directory, under which there are subdirectories for kube (Kubernetes) and OpenShift.  Go to the directory that corresponds to the cluster where the OpsSight Connector will be installed.

## Interactive Install

The simplest way to install the OpsSight Connector is to run the install script in interactive mode:

`./install.sh --prompt -M`

Note: It's strongly encouraged that users pass the `-M` flag to install the Prometheus Metrics as part of the OpsSight Connector installation, hence we show it as a default option above.

This will start the OpsSight Connector installation process and prompt for 5 pieces of information:

- **Hub Server Host** - The host where the Black Duck Hub is running.  If the Black Duck Hub is running in the cluster but in a different namespace/project then it can be accessed by entering nginx-webapp-logstash.\<namespace\>.svc. From Black Duck Hub 4.5.0, it can be accessed from webserver.\<namespace\>.svc.
- **Hub Server Port** - The port where the Black Duck Hub is listening for connections.  By default this is port 443
- **Hub User** - The name of a user with _code-scanner_ access to the Black Duck Hub
- **Hub User Password** - The password for the user with _code-scanner_ access to the Black Duck Hub
- **Maximum Number of Concurrent Scans** - The maximum number of scans that can be active at one time

Once the above information is provided the installer will begin the installation process.

## Unattended Install

The OpsSight Connector can be installed without human interaction by passing the needed information via command line flags.  This is accomplished by running:

`./install.sh --hub-host <host> --hub-user <user> --hub-password <password> --hub-port <port> --hub-max-concurrent-scans <num> -M`

The options correspond to the information that is asked when using the Interactive Install method:

- **host** - The host where the Black Duck Hub is running.  If the Black Duck Hub is running in the cluster but in a different namespace/project then it can be accessed by entering nginx-webapp-logstash.\<namespace\>.svc. From Black Duck Hub 4.5.0, it can be accessed from webserver.\<namespace\>.svc.
- **port** - The port where the Black Duck Hub is listening for connections.  By default this is port 443
- **user** - The name of a user with _code-scanner_ access to the Black Duck Hub
- **password** - The password for the user with _code-scanner_ access to the Black Duck Hub
- **num** - The maximum number of scans that can be active at one time
- **M** - Enable the prometheus metrics master.

The installer will proceed with the installation without prompting the user for any information.

# Installation Options

The installer uses default settings when configuring the OpsSight Connector deployer, but those defaults may not be appropriate for all environments.  The installer provides some additional options to help in these cases.

## Image Registry Options

Make sure you read about how to test a release candidate if you are looking to test the latest OpsSight builds: See [this page](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight:-Testing-a-release-candidate) for details.

By default the installer will configure the OpsSight Connector deployer pod to pull images from Docker Hub with a specific tag.  This means the cluster must have access to Docker Hub in order for the deployment to succeed.  If the cluster does not have access to Docker Hub but does have access to a local Docker registry, then the OpsSight images would need to be downloaded from Docker Hub and loaded into the local Docker registry.  Then the OpsSight Connector installer can be configured to point the deployer at that local Docker registry using the following options:

- **container-registry** - The name of the container registry.  This defaults to "docker.io"
- **image-repository** - The name of the image repository in the container registry.  This defaults to "blackducksoftware"
- **default-container-version** - The image tag.  Defaults to "2.0.0"

If you plan to use the [Red Hat Container Catalog](https://access.redhat.com/containers/) or other secure/air-gapped registry, see the [Red Hat Container Catalog page](https://github.com/blackducksoftware/opssight-connector/wiki/Installing-the-OpsSight-Connector-from-the-Red-Hat-Container-Catalog).

## Container Resource Options

By default the installer will configure the OpsSight Connector deployer with minimal cpu and memory requirements for the OpsSight Connector components.  If those defaults are insufficient or increased performance is desired, the installer can configure the OpsSight Connector deployer to use more resources when deploying the OpsSight Connector components by using the following options:

- **container-default-cpu** - The amount of CPU to request for each OpsSight pod.  Defaults to 300m
- **container-default-memory** - The amount of memory to request for each OpsSight pod.  Defaults to 1300Mi

## Prometheus

As mentioned, `-M` will enable a Prometheus master to collect and visualize your metrics.  In almost all cases we recommend running this (unless you plan to collect metrics on your own or have another Prometheus metrics master that you want to use).