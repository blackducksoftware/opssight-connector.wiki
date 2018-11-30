## Introduction

This page describes how to install the OpsSight Connector from a secure registry rather than from Docker Hub. This page covers installing from the Red Hat Container Catalog.

## Pre-installation Steps

  * If you wish to pull images from a secure registry of your choosing, then you must first download the images and push them into your registry. For help with this, see [[Pushing OpsSight Images to a Secure Registry]].
  * If using a secure registry (either Red Hat or something else), log in using the [Secure Registry Login](https://github.com/blackducksoftware/synopsys-operator/wiki/Secure-Registry-Login) instructions.

## Installation Steps

* Download the release artifacts:
  ```
  wget https://github.com/blackducksoftware/opssight-connector/archive/2.2.0.tar.gz
  ```
  If you would like to download a different version, substitute the appropriate version in the filename, above.

* Uncompress and un-tar the downloaded file:
  ```
  gunzip 2.2.0.tar.gz
  tar -xvf 2.2.0.tar
  ```

* cd into the secured-registry directory:
  ```
  cd install/secured-registry
  ```

* Run OpsSight Connector installer:
  ```
  cd opssight
  ./install-opssight.sh --docker-config <DOCKER_CONFIGURATION>
  ```
  **Note:** 
  During the OpsSight Connector installation: 
  * Generic file-based secret will be created using the Docker configuration file (which contains the secure registry credentials). 
  * The above secret will be linked to the ```default```, ```opssight-processor``` and ```opssight-scanner``` service accounts. 
  * The linking of secret to service accounts gives the pod the ability to download the secure-registry images.