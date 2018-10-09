## Introduction

As described in detail in the [[Component Architecture]] page, the OpsSight Connector inherits from a number of upstream open-source projects. These OpsSight Connector components are modular and loosely coupled, which allows them to be replaced easily with different implementations that might fit a certain use case. Feel free to raise an issue in the upstream components to begin a dialog about modifying these projects.

## Upstream Components

To determine which component to modify to achieve a particular objective, first familiarize yourself with the OpsSight [[Component Architecture]]. Then, consider investigating changes to the following components:
* [Perceptor](https://github.com/blackducksoftware/perceptor) - Communicates with Black Duck, schedules scans
* [Perceivers](https://github.com/blackducksoftware/perceivers) - Detects new pods and images, adds labels and annotations
* [Perceptor Scanner](https://github.com/blackducksoftware/perceptor-scanner) - Grabs images and launches scans

As an example of a useful customization, see the [[Custom Image Getters]] page.  This shows how to replace the standard image getter container (part of the Perceptor Scanner) with custom code.

Note: There is also an upstream project called [Perceptor Protoform](https://github.com/blackducksoftware/perceptor-protoform) that is responsible for the implementation of the Black Duck Operator, which assists in the deployment of Black Duck components. It is not part of the OpsSight Connector *per se*, but would be worth a look if you're interesting in changing how OpsSight is deployed.

## Previous versions

The first version of the OpsSight Connector was developed in a separate project called the [ose-scanner](https://github.com/blackducksoftware/ose-scanner). It has been deprecated and replaced with the opssight-connector project, but is retained for historical purposes.