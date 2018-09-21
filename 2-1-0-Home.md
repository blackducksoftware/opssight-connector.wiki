# NOTE: These are pre-release notes for OpsSight 2.1.0.  Do not use them unless you are running from perceptor-protoform upstream bits.
# If you are a Black Duck customer, consult with support before trying to use these bits.  They are UNRELEASED.

That said, this is a sneak preview of what OpsSight 2.1+, which is completely operator based.

# Welcome to the opssight-connector Developer's Guide!

## In a hurry to try OpsSight?

If not, skip this section.  However, for those hungry to just get started, here you go:

- Clone this repo.  Log into `kubectl` (or `oc`).
- cd to the `install/` directory.

# Welcome to the OpsSight Developers' Guide

- This is a great place to *learn about and quickly get started with the OpsSight product* and its various configuration settings.   It also has a several *deep* articles about the theoretical and technological underpinnings of the OpsSight product and Kubernetes/OpenShift ecosystems.
- Contact your Black Duck support team for *formal documentation* or specific questions.  
- If you're interested in contributing to this wiki, *create an issue* with your suggested articles/changes, and a maintainer will vet/incorporate them (and of course credit you for your generosity).
- Note that *if you're looking for information about OpsSight 1x*, you can find it here https://github.com/blackducksoftware/ose-scanner.

See the About page if you want to learn more about this product, and aren't quite sure who to ask.

## OpsSight Developer Documentation

Starting with OpsSight 2.1.0, all installation and configuration of OpsSight is done via the Black Duck operator.

The Black Duck operator is a single controller container, which runs inside your cluster, and configures OpsSight,
alongside several Black Duck instances, for you.

This essentially gives you an "On-premesis SAAS" which you can use to deploy/un-deploy pieces of the Black Duck stack in complete automation.

### Installation of the End-to-End OpsSight Solution

To install Black Duck OpsSight, you need to install both the OpsSight Connector, as well as one or more Black Duck instances to which the Connector can send scan data to.  

First, install the "operator", which manages all of these installations for you:

```
wget https://blackducksoftware/opssight-connector-2.1.0-tar.gz
cd install/
export REGISTRATION_KEY=(paste your registration key here)
export NAMESPACE=blackduck-operator
./install.sh namespace-for-operator my-blackduck-reg-key 2.1.0
```

After you've installed the operator, you can create a new OpsSight Connector, by using `oc` or `kubectl` to create
the following:

- OpenShift users: You may need to replace "kubectl" with "oc".

```
curl https://github.com/blackducksoftware/opssight-connector/blob/master/install/connector.yaml | kubectl create -f -
```

Next, create one (or more) small Black Duck instances which OpsSight can use to scan against:

```
# Run this as many times as you want: each instance will create a Black Duck instance that OpsSight can leverage.
curl https://github.com/blackducksoftware/opssight-connector/blob/master/install/hub.yaml | kubectl create -f -
```

### Installation of Black Duck components using the Black Duck Operator

The Black Duck operator, which runs in the background of your cluster, can be used to install any number of Black Duck products in a cloud-native environment.

Every operator component ships with a CRD (Custom Resource Definition), which is a Kubernetes concept for defining a cloud native application, in such a way that its configuration can be watched, and responded to, by a "controller".

If you are building a custom Black Duck deployment, you can bootstrap it with the Black Duck operator, and then use `kubectl` or `oc` to edit the individual resources associated with it.

Examples will flow into this repository over time.

