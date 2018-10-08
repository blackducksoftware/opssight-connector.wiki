## Introduction

The OpsSight Connector works in conjunction with Synopsys' Black Duck offering to provide software-composition analysis for cloud-native environments.

## Details

The OpsSight Connector:
* detects the addition of new pods and images introduced into a cluster
* scans pods and images for open-source-related security risks
* annotates/labels cluster objects to reflect discovered risks
* provides metrics information on container scanning to an optional Prometheus metrics component
* provides an "operator" mechanism that makes it easy to deploy additional Black Duck server instances 

OpsSight supports Kubernetes and Red Hat OpenShift.  OpsSight publishes real-time metrics on the progress of scanning images and annotating/labeling them, so that from an operations perspective, you have a global view of your security auditing pipeline.  The OpsSight Connector requires a Black Duck deployment.

The OpsSight Developers' Guide describes some of the implementation and operation details of OpsSight to give administrators a comprehensive view of not only how to install OpsSight, but how to tune it, curate its results, and, potentially, even extend it to implement custom functionality or use logic custom to your data center.

## OpsSight Architecture

The following diagram shows how the OpsSight offering incorporates "upstream" components ("Perceptor", "Perceiver, etc.) to provide a total discovery/scanning/reporting solution. (OpsSight components shown in purple.) 

![Opssight architecture (based on the Perceptor distributed platform for Kubernetes event monitoring and remediation)](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/perceptor-opssight.png)