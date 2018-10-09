# OpsSight Connector Developers' Guide

Welcome to the OpsSight Connector Developers' Guide!

The OpsSight Connector works with Black Duck to scan applications in your cloud-native environment (Kubernetes and OpenShift) for open-source security vulnerabilities. The OpsSight Connector:
* discovers new objects in your cluster
* determines their content and sends signature information to one or more Black Duck instances
* receives security-scan information back from the Black Duck
* annotates and labels cluster objects with security status
* provides metrics about security scanning rates

(See the [About page](https://github.com/blackducksoftware/opssight-connector/wiki/About) for more information about the capabilities of OpsSight.)

This wiki provides information for *developers* who wish to contribute to the OpsSight Connector, which is 100% open source. This wiki contains the latest technical information on the OpsSight Connector, and may describe versions that are not yet released. If you simply wish to *use* the latest released and supported version of OpsSight, please reference the [official OpsSight documentation](https://blackducksoftware.atlassian.net/wiki/spaces/BDLM/pages/107675723/Black+Duck+OpsSight). 

## Get up and Running with OpsSight 2.1.0 in 10 minutes !

The best way to install OpsSight is to quickly get a simple installation running, and evolve it over time to meet your needs.

## 1) Install the "Blackduck Operator":

```
wget https://github.com/blackducksoftware/opssight-connector/archive/2.1.0.zip
unzip 2.1.0.zip
cd opssight-connector-2.1.0/kube/
./install.sh <namespace-for-operator> <my-blackduck-reg-key> 2.1.0
```

## 2) Create an OpsSight Installation

After you've installed the operator, you can create a new OpsSight Connector, by using `oc` or `kubectl` to create the following (openshift users, replace `kubectl` with `oc`).

```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.0/examples/opssight_with_min_parameter.yaml
```

Note that step 3 can be done with Ephemeral, or durable hubs.  For a very quick start, just use ephemeral hubs.  Otherwise, skip to the *Durable Hubs* section.

## 3) Setup an ephemeral Blackduck Instance (or several)

### Use Ephemeral Hubs

Now create a hub (or a few hubs) each instance will create a Black Duck instance that OpsSight can leverage to scan.  The more instances, the faster you'll scan everything in your cluster!
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.x/examples/hub_no_backup.yaml
```
## 4a) Fine tune the way you deploy blackduck.

Blackduck can be deployed [using different proxy or certificate settings](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-Post-Configuration).  These can easily be setup after you install your hub, wehter or not it has started scanning data.

## 4b) Setup a permanant blackduck instances, if needed.

Now that OpsSight is up and running, if you prefer to use persistent hubs for your data, follow the directions on the [Making Hubs Persistent](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-Making-Hubs-Persistent) page to create new hubs.  When your done setting up blackduck storage support, you can delete your existing ephemeral hubs, and all your data will be rescanned and backed up in a durable fashion.

As your hubs fill up with data over time, you can continue creating new ones, or delete old ones and recreate them.  OpsSight will do the "right thing" and figure out what needs to be rescanned if you lose data.
