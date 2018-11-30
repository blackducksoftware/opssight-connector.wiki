## Introduction

This page describes how to install the OpsSight Connector from the Red Hat Container Catalog rather than from Docker Hub.

## Installation Steps

- Login to Docker using the steps [here](https://github.com/blackducksoftware/synopsys-operator/wiki/Red-Hat-Container-Catalog-Special-Install-Instructions).


- Download the OpsSight connector installer from [here](https://github.com/blackducksoftware/opssight-connector/releases).

- Unzip the files and ```cd install/secured-registry```

- Run the install script to install Synopsys Operator:
  ```
  cd operator
  ./install.sh --registration-key <<BLACKDUCK_REGISTRATION_KEY>> --docker-config <<DOCKER_CONFIGURATION>>
  ```
  **Note:** 
  During the Black Duck Operator installation: 
  - Generic file-based secret will be created using the Docker configuration file (which contains the Red Hat Container registry credentials). 
  - The above secret will be linked to the ```blackduck-operator``` and ```default``` service accounts. 
  - The linking of secret to service accounts gives the pod the ability to download the RHCC images.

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