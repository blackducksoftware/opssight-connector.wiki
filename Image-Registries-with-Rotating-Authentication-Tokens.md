## Introduction

OpsSight Connector contains a component called the "image getter" that is responsible for extracting images from a container registry so that the images can be scanned. In certain environments access to the default container registry can be protected with a rotating authentication token that is replaced at regular intervals.  For example, in Amazon Elastic Container Services (EKS), the Elastic Container Registry (ECR) leverages tokens that expired by default after every 12 hours.  If the token expires, then when the OpsSight Connector asks the Docker daemon to extract the image, the extraction will fail.

Synopsys provides an optional component ("OpsSight Cloud Auth") that can be installed that will automatically refresh the rotating token. This component can be found in the following GitHub Repository:
https://github.com/blackducksoftware/opssight-connector/tree/release-2.2.x/cmd/opssight-cloud-auth

To deploy OpsSight Cloud Auth in your cluster, you must first modify a few values in the appropriate YAML file. 

Note: Currently, only Amazon EKS and Google Cloud are supported. For help with other cloud providers, please contact opssight-info@synopsys.com.

## Pre-requisite
Before deploying the OpsSight Cloud Auth in your cluster, make sure that in `opssight` configmap,  there should be an entry for the image registry to be scanned without password token. 
For e.g.
``` 
"ImageFacade":{"PrivateDockerRegistries":[{"URL":<<IMAGE_REGISTRY>>,"User":"<<USER_NAME>>","Password": ""}]}
``` 

## AWS EKS setup

#### Providing Custom Values

Before you begin, modify the following environment values in `opssight-cloud-auth-ecr.yaml`:
* `AWS_ACCESS_KEY_ID`: Credentials user id to access AWS
* `AWS_SECRET_ACCESS_KEY`: Credentials to access AWS
* `AWS_ACCOUNT_IDS` : Comma separated list of AWS Account Ids
* `AWS_REGION`: (optional) Can override the default AWS region by setting this variable. Default: us-east-1
* `AWS_ASSUME_ROLE`: (optional) can provide a role ARN that will be assumed for getting ECR authorization tokens
* `AWS_SESSION_TOKEN`: (optional) Session tokens to access AWS

Note: All the secret values should be base64 encoded (`echo -n "secret-key" | base64`)

Note: The default credential refresh interval is 60 minutes. To change the default value, edit the `REFRESH_IN_MINUTES` value.

#### Deployment
 
To install the app, execute the `opssight-cloud-auth-ecr.yaml` using the command:

```kubectl create -f opssight-cloud-auth-ecr.yaml```

## GCR setup

#### Parameters

Before you begin, modify the following environment values in `opssight-cloud-auth-gcr.yaml`:

* `application_default_credentials.json`: Google cloud credentials
  Execute `base64 -w 0 <<PATH_TO_CREDENTIALS_FILE>>/application_default_credentials.json` and copy the output to the `opssight-cloud-auth-gcr.yaml` secrets
* `GCR_URL`: Url for the Google cloud registry

Note: The default credential refresh interval is 60 minutes. To change the default value, edit the `REFRESH_IN_MINUTES` value.

#### Deployment
 
To install the app, execute the `opssight-cloud-auth-gcr.yaml` using the command:

```kubectl create -f opssight-cloud-auth-gcr.yaml```