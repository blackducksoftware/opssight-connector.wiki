## Introduction

This page describes how to install the OpsSight Connector from a secure registry rather than from Docker Hub. This page covers installing from the Red Hat Container Catalog.

## Installation Steps

- Login to Docker using the steps [here](https://github.com/blackducksoftware/synopsys-operator/wiki/Secure-Registry-Login).

- Download the OpsSight connector installer from [here](https://github.com/blackducksoftware/opssight-connector/releases).

- Unzip the files and ```cd install/secured-registry```

- Run OpsSight Connector installer:
  ```
  cd opssight
  ./install-opssight.sh --docker-config <<DOCKER_CONFIGURATION>>
  ```
  **Note:** 
  During the OpsSight installation: 
  - Generic file-based secret will be created using the Docker configuration file (which contains the Red Hat Container registry credentials). 
  - The above secret will be linked to the ```default```, ```opssight-processor``` and ```opssight-scanner``` service accounts. 
  - The linking of secret to service accounts gives the pod the ability to download the RHCC images.