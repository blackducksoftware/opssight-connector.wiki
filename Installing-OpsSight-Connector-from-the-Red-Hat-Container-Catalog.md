## Location of OpsSight Connector images

OpsSight Connector images are published in two cloud-based container registries:
* [Docker Hub](https://hub.docker.com/)
* [Red Hat Container Catalog](https://access.redhat.com/containers/)

By default, the OpsSight Connector installation mechanism will pull from Docker Hub. OpsSight Connector images in this case are based on *centos* and scratch. If you prefer, you can instruct the installation mechanism to pull OpsSight Connector images from the Red Hat Container Catalog, which provides the following features:
* The images are independently vetted by Red Hat as being a secure and trusted component of the Red Hat Enterprise Linux ecosystem
* These images are based on *RHEL* and scratch.

Follow the instructions below if you'd like to pull the OpsSight Connector images from the Red Hat Container Catalog.

## Installing from the Red Hat Container Catalog

Before you begin: The Red Hat Connect Partner Registry (registry.connect.redhat.com) does not accept the auto-generated dockercfg secret type. A generic file-based secret must be created using the generated file from a docker login command.

- Docker login to the Red Hat Customer Portal (Container Registry)
  ```
  docker login -u <<RED_HAT_CUSTOMER_PORTAL_USER_ID>> registry.connect.redhat.com
  ```

- The above command will prompt for the password. Provide the password and hit enter and make sure that a "Login Succeeded" message displays in the console.

  **Note**: Once the Docker login is successful, the "registry.connect.redhat.com" Docker registry will be added to the Docker configuration. You can verify this by opening the ".docker/config.json" file, which should exist your user directory.
  ```
  {
        "auths": {
                "registry.connect.redhat.com": {
                        "auth": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                }
        }
  }
  ```

- Download the OpsSight connector installer from [here](https://github.com/blackducksoftware/opssight-connector/releases).

- Unzip the files and ```cd install/secured-registry```

- Run Black Duck installer:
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