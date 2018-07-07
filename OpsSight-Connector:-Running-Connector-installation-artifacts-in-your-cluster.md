## Docker Hub

OpsSight 2.x images are published and available inside Docker Hub.  These images are based on *centos* and scratch.

## Red Hat Container Catalog

OpsSight 2.x images are published and available inside the Red Hat Container Catalog. These images are based on *RHEL* and scratch. 

**Note:** The Red Hat Connect Partner Registry (registry.connect.redhat.com) does not accept the auto-generated dockercfg secret type. A generic file-based secret must be created using the generated file from a docker login command.

### Below are the instructions on how to install the OpsSight Connector using Red Hat container catalog images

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