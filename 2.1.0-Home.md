# Quick (Ephemeral) Installation

To install Black Duck OpsSight, you need to install both the OpsSight Connector, as well as one or more Black Duck instances to which the Connector can send scan data to.  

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

## 3) Setup a Blackduck Instance (or several)

### Use Ephemeral Hubs

Now create a hub (or a few hubs) each instance will create a Black Duck instance that OpsSight can leverage to scan.  The more instances, the faster you'll scan everything in your cluster!
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.x/examples/hub_no_backup.yaml
```

If you prefer to use persistent hubs for your data, follow the directions on the [Making Hubs Persistent](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-Making-Hubs-Persistent) page.