# Welcome to the OpsSight Wiki for the 2.1.0 pre-release!

## Getting started quickly

The OpsSight connector is installed with the *blackduck operator*, and runs natively on any kubernetes cluster which supports Kubernete's [Custom Resource Defintions](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/), so you can install it very easily: 

### 1) Run this

Replace the REG_KEY with your valid blackduck registration key first.

```
OPERATOR_NAMESPACE=blackduck
REG_KEY=123456789
wget https://github.com/blackducksoftware/opssight-connector/archive/2.1.0.zip
unzip 2.1.0.zip
cd opssight-connector-2.1.0/kube/
./install.sh $OPERATOR_NAMESPACE $REG_KEY 2.1.0
```

### 2) Post install: create the opssight connector to scan everything in your cluster:

```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.0/examples/opssight_with_min_parameter.yaml
```

### 3) After installing the connector, make sure you have a hub available:

```
# Run this as many times as you want: each instance will create a Black Duck instance that OpsSight can leverage.
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.x/examples/hub_no_backup.yaml
``` 