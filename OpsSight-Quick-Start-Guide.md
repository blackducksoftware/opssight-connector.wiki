## Introduction

This page describes how to quickly get up and running with OpsSight. Although these instructions are best suited for creating an evaluation/testing deployment of OpsSight, OpsSight deployed in the manner described below could be modified over time to function in a production environment.

To deploy OpsSight, you must install three components: The Black Duck Operator, the OpsSight Connector, and one or more Black Duck servers. Once these are are installed, you can customize your OpsSight configuration to suit your needs.

## Component Installation

### 1) Black Duck Operator



```
git clone -b release-2.1.x --single-branch https://github.com/blackducksoftware/opssight-connector.git
cd opssight-connector/install/openshift
./install.sh blackduck-operator <my-blackduck-reg-key> 2.1.0
```

### 2) OpsSight Connector

After you've installed the operator, you can create a new OpsSight Connector, by using `oc` or `kubectl` to create the following (openshift users, replace `kubectl` with `oc`).

```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.0/examples/opssight_with_min_parameter.yaml
```

Note that step 3 can be done with Ephemeral, or durable hubs.  For a very quick start, just use ephemeral hubs.  Otherwise, skip to the *Setting up permanent Black Duck instances* section.

### 3) Ephemeral Black Duck Server

Now create a hub (or a few hubs) each instance will create a Black Duck instance that OpsSight can leverage to scan.  The more instances, the faster you'll scan everything in your cluster!
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.x/examples/hub_no_backup.yaml
```
## Post-installation Configuration

### Fine tune the way you deploy Black Duck

Black Duck can be deployed [using different proxy or certificate settings](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-Post-Installation).  These can easily be set up before or after you install your Black Duck instance, whether or not it has started scanning data.

### Setting up permanent Black Duck instances

If you prefer to use persistent Black Duck instances for your data, follow the directions at [Making Hubs Persistent](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-Making-Black-Duck-Instances-Persistent) page to create new Black Duck instances.  When you're done setting up Black Duck storage support, you can delete your existing ephemeral Black Duck instances and all your data will be rescanned and backed up in a durable fashion.

As your Black Duck instances fill up with data over time, you can continue creating new ones or delete old ones and recreate them. OpsSight will do the "right thing" and figure out what needs to be rescanned if you lose data.