## Docker Hub

OpsSight 2.x images are published and available inside Docker Hub.  These images are based on *centos* and scratch.

## Red Hat Container Catalog

OpsSight 2.x images are published and available inside the Red Hat Container Catalog. These images are based on *RHEL* and scratch.

### Below are the instructions on how to install the OpsSight Connector using Red Hat container catalog images

Note: In the commands below, you may need to replace the tag "2.0.1-1" with whatever version of the OpsSight Connector you wish to install.

- Docker login to the Red Hat Customer Portal (Container Registry)
  ```
  docker login -u <<RED_HAT_CUSTOMER_PORTAL_USER_ID>> registry.connect.redhat.com
  ```
  The above command will prompt for the password. Provide the password and hit enter and make sure that a "Login Succeeded" message displays in the console.

- Docker pull OpsSight Connector images
  ```
  docker pull registry.connect.redhat.com/blackducksoftware/opssight-core-v2:2.0.1-1
  docker pull registry.connect.redhat.com/blackducksoftware/opssight-image-processor-v2:2.0.1-1
  docker pull registry.connect.redhat.com/blackducksoftware/opssight-pod-processor-v2:2.0.1-1
  docker pull registry.connect.redhat.com/blackducksoftware/opssight-image-getter-v2:2.0.1-1
  docker pull registry.connect.redhat.com/blackducksoftware/opssight-scanner-v2:2.0.1-1
  docker pull registry.connect.redhat.com/blackducksoftware/opssight-deployer-v2:2.0.1-1 
  ``` 
- Create the namespace blackducksoftware to push the OpsSight Connector images from the Red Hat Container Catalog to the OpenShift internal Docker registry.
  ```
  oc create ns blackducksoftware
  ```
- Now you must determine your OpenShift internal Docker registry IP and port. To do this, issue the following commands:
  ```
  oc get svc docker-registry -n default
  ```
- Docker tag to OpenShift internal Docker registry
  ```
  docker tag registry.connect.redhat.com/blackducksoftware/opssight-core-v2:2.0.1-1 <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-core-v2:2.0.1-1
  docker tag registry.connect.redhat.com/blackducksoftware/opssight-image-processor-v2:2.0.1-1 <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-image-processor-v2:2.0.1-1
  docker tag registry.connect.redhat.com/blackducksoftware/opssight-pod-processor-v2:2.0.1-1 <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-pod-processor-v2:2.0.1-1
  docker tag registry.connect.redhat.com/blackducksoftware/opssight-image-getter-v2:2.0.1-1 <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-image-getter-v2:2.0.1-1
  docker tag registry.connect.redhat.com/blackducksoftware/opssight-scanner-v2:2.0.1-1 <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-scanner-v2:2.0.1-1
  docker tag registry.connect.redhat.com/blackducksoftware/opssight-deployer-v2:2.0.1-1 <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-deployer-v2:2.0.1-1
  ```
- Docker login to the OpenShift internal Docker Registry
  ```
  docker login -u <<OPENSHIFT_USER_ID>> <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>
  ```
  The above command will prompt for the password. Provide the password and hit enter and make sure that a "Login Succeeded" message displays in the console.
- Docker push from the local Docker Registry to OpenShift internal Docker registry
  ```
  docker push <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-core-v2:2.0.1-1
  docker push <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-image-processor-v2:2.0.1-1
  docker push <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-pod-processor-v2:2.0.1-1
  docker push <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-image-getter-v2:2.0.1-1
  docker push <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-scanner-v2:2.0.1-1
  docker push <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>/blackducksoftware/opssight-deployer-v2:2.0.1-1
  ```
- Modify the "image" field in the image-regsitry.json file to add "-v2" on every images
  ```
  For example, change "opssight-core" to "opssight-core-v2"
  ```
- Modify the "tag" field to match your tag name
  ```
  For example, change "2.0.0" to "2.0.1-1"
  ```
- Run OpsSight Connector's installer with the `-c` option, which sets the container's parent registry i.e. -c <<OPENSHIFT_DOCKER_REGISTRY_IP>>:<<OPENSHIFT_DOCKER_REGISTRY_PORT>>

### Below are instructions on how to customize *any* pullable registry.

In a case where you choose to use registries not in Docker Hub, you will have to do the following.

- Modify the "image" field in the image-regsitry.json file to match your image name.
- Modify the "tag" field to match your tag name.
- Run OpsSight Connector's installer with the `-c` option, which sets the container's parent registry.  

As an example, if running from Red Hat's Container Catalog, you would use the `-c registry.connect.redhat.com` as a command line option, with image names set as follows in your image-registry.json file:

```
{
  "pod": [
    {
      "name": "pod-perceiver",
      "image": "opssight-pod-processor-v2",
      "tag": "2.0.1-1"
    },
    ...
  ]

}
```