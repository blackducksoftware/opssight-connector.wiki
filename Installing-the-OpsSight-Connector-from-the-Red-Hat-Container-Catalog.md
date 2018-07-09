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
  - Once the Docker login is successful, make sure that "registry.connect.redhat.com" Docker registry is added to the Docker configuration.

- Run OpsSight Connector's installer with 
  - `-c` option, which sets the container's parent registry
  - `--rhcc` option, which enables the Red Hat Container Catalog (RHCC)
  - `-D` option, which sets the Docker configuration path (default: ~/.docker/config.json)
  - `-v` option, which sets the version of the OpsSight Connector you wish to install from RHCC
  ```
  ./install.sh --prompt -c "registry.connect.redhat.com" --rhcc -D "~/.docker/config.json" -v "2.0.1-4"
  ```
  **Note:** 
  During the installation, 
  - Generic file-based secret will be created using the Docker configuration file (which contains the Red Hat Container registry credentials). 
  - The above secret will be linked to Protoform and Scanner service account. 
  - The linking of secret to Protoform service account provides the ability to the pod to download the RHCC images
  - The linking of secret to Perceptor Scanner service account provides the ability to scan the RHCC images