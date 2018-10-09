# Welcome to the OpsSight Wiki for the 2.1.0 pre-release!

## Getting started quickly

The OpsSight connector is installed with the *blackduck operator*, and runs natively on any kubernetes cluster which supports Kubernete's [Custom Resource Defintions](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/), so you can install it very easily: 

Replace the REG_KEY and OPERATOR_NAMESPACE values as needed before running...

```
OPERATOR_NAMESPACE=blackduck
REG_KEY=123456789
wget https://github.com/blackducksoftware/opssight-connector/archive/2.1.0.zip
unzip 2.1.0.zip
cd opssight-connector-2.1.0/kube/
./install.sh $OPERATOR_NAMESPACE $REG_KEY 2.1.0
```

### Post install: create the opssight connector to scan everything in your cluster:

```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.0/examples/opssight_with_min_parameter.yaml
```

### After installing the connector, make sure you have a hub available:

```
# Run this as many times as you want: each instance will create a Black Duck instance that OpsSight can leverage.
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.x/examples/hub_no_backup.yaml
```

## How does this all work ? 

Installation of Black Duck components using the Black Duck Operator
The Black Duck operator, which runs in the background of your cluster, can be used to install any number of Black Duck products in a cloud-native environment.

Every operator component ships with a CRD (Custom Resource Definition), which is a Kubernetes concept for defining a cloud native application, in such a way that its configuration can be watched, and responded to, by a "controller".

If you are building a custom Black Duck deployment, you can bootstrap it with the Black Duck operator, and then use kubectl or oc to edit the individual resources associated with it.

Examples will flow into this repository over time.