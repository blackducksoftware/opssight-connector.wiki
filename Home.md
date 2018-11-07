# OpsSight Connector Developers' Guide

Welcome to the OpsSight Connector Developers' Guide! This document describes the design and architecture of the OpsSight Connector. It also describes how to install the product, and to contribute to its development.

## Introduction
The OpsSight Connector works with Black Duck to scan applications in your cloud-native environment (Kubernetes and OpenShift) for open-source security vulnerabilities. The OpsSight Connector:
* discovers new objects in your cluster
* determines their content and sends signature information to one or more Black Duck instances
* receives security-scan information back from the Black Duck
* annotates and labels cluster objects with security status
* provides metrics about security scanning rates

## Audience
The OpsSight Developers' Guide provides information for **developers** who wish to contribute to the OpsSight Connector, which is 100% open source. This guide gives developers a comprehensive view of not only how to install OpsSight, but how to tune it, curate its results, and extend it to implement custom functionality or use logic custom to your data center.

Note: If you simply wish to **use** the latest released and supported version of OpsSight, please reference the [official OpsSight documentation](https://blackducksoftware.atlassian.net/wiki/spaces/BDLM/pages/107675723/Black+Duck+OpsSight). 

## Versions
This wiki contains the latest technical information on the OpsSight Connector, and may describe versions that are not yet released. 

Unless otherwise specified, this Developers' Guide describes version **2.1.0** of the OpsSight Connector, which is  the latest stable and released version of OpsSight. See the [[Release Notes]] page for the latest information on OpsSight Connector releases.

## Getting Started

There are 2 typical paths users go down when they are interested in OpsSight: Learn by reading, or learn by doing.  For developers and/or openshift/kubernetes adminsitrators, the latter might be faster and more enjoyable.


#### Option 1) Learn about OpsSight by reading the documentation comprehensively, and then deploy it at a later date.

Its good to learn about opssight before deploying it in production.  If you want to do a POC, and consider yourself well versed in operations and/or blackduck administration, skip to the next section.

Otherwise, the following is a systematic, extensive end to end walk through of the professionally supported and currently documented OpsSight product.

This wiki contains extensive information on the architecture and capabilities of OpsSight. To get started, it is best to start with the links, below. The sidebar on the right of each page also contains links to the most important pages.
* [[Before You Begin]]
* [[Overview]]
* [[Component Architecture]]
* [[Release Notes]]
* [Official Customer Docs](https://blackducksoftware.atlassian.net/wiki/spaces/BDLM/pages/107675723/Black+Duck+OpsSight)
* [[Contact Us]]

#### Option 2) Learn about OpsSight by deploying it right now, and iterate your deployment into production.

Highly recommended for those well versed in blackduck, kubernetes, or both.  This will get you up and running within minutes, so you can evaluate the product and how it fits in with your production needs, and how you need to evolve your configuration.

Just do a few simple replacements to the commands below (i.e. swap out "openshift" with "kube" if your running kubernetes, replace the registration key with your hub registration key), and your off to the races with *the blackduck operator* as well as *the opssight connector*.  Note these directions can also be used to run the *blackduck operator* without running the connector product.
 
```
git clone -b release-2.1.0 --single-branch https://github.com/blackducksoftware/opssight-connector.git
cd opssight-connector/install/openshift
./install.sh blackduck-operator my-blackduck-reg-key 2.1.0
```
After the operator is installed, you can create an opssight installation:
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-
2.1.0/examples/opssight_with_min_parameter.yaml
```
And then, create a blackduck instance:
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.0/examples/hub_no_backup.yaml
```