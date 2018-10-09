# OpsSight Connector Developers' Guide

Welcome to the OpsSight Connector Developers' Guide! This document describes the design and architecture of the OpsSight Connector.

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

Unless otherwise specified, this Developers' Guide describes version **2.1.0** of the OpsSight Connector, which is still under development.  The latest stable and released version of OpsSight is **2.0.3**. See the [[Release Notes]] page for the latest information on OpsSight Connector releases.

## Getting Started
This wiki contains extensive information on the architecture and capabilities of OpsSight. To get started, it is best to start with the links, below. The sidebar on the right of each page also contains links to the most important pages.
* [[Before You Begin]]
* [[Overview]]
* [[Component Architecture]]
* [[Release Notes]]
* [Official Customer Docs](https://blackducksoftware.atlassian.net/wiki/spaces/BDLM/pages/107675723/Black+Duck+OpsSight)
* [[Contact Us]]

