## Introduction

The OpsSight Connector works with Synopsys' Black Duck offering to provide software-composition analysis for cloud-native environments.

## Details

The OpsSight Connector:
* detects the addition of new pods and images introduced into a cluster
* scans pods and images for open-source-related security risks
* annotates/labels cluster objects to reflect discovered risks
* provides metrics information on container scanning to an optional Prometheus metrics component
* provides an "operator" mechanism that makes it easy to deploy additional Black Duck server instances 

OpsSight supports Kubernetes and Red Hat OpenShift.  OpsSight publishes real-time metrics on the progress of scanning images and annotating/labeling them, so that from an operations perspective, you have a global view of your security auditing pipeline.  The OpsSight Connector requires a Black Duck deployment.

## OpsSight Architecture

The following diagram shows how the OpsSight offering incorporates "upstream" components ("Perceptor", "Perceiver", etc.) to provide a total discovery/scanning/reporting solution.

(OpsSight "downstream" components are shown in purple.) 

![OpsSight architecture diagram](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/perceptor-opssight.png)

For more information on OpsSight Architecture, see the [[Component Architecture]] page.