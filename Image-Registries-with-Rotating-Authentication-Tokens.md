## Introduction

GitHub Repository:
 
https://github.com/blackducksoftware/opssight-connector/tree/release-2.2.x/cmd/opssight-cloud-auth
 
Note: The `opssight-cloud-auth-<<cloud-provider>>.yaml` file points to `docker.io/blackducksoftware/opssight-cloud-auth:2.2.2-RC`.
 
## AWS EKS setup
 
#### Parameters:
 
The following parameters are driven through the app via Environment variables. Those environment variables are taken from the secret. Modify the `opssight-cloud-auth-ecr.yaml` to set those secrets. All the secret value should be base64 encoded (`echo -n "secret-key" | base64`)
* `AWS_ACCESS_KEY_ID`: Credentials user id to access AWS
* `AWS_SECRET_ACCESS_KEY`: Credentials to access AWS
* `AWS_ACCOUNT_IDS` : Comma separated list of AWS Account Ids
* `AWS_REGION`: (optional) Can override the default AWS region by setting this variable. Default: us-east-1
* `AWS_ASSUME_ROLE`: (optional) can provide a role ARN that will be assumed for getting ECR authorization tokens
* `AWS_SESSION_TOKEN`: (optional) Session tokens to access AWS

Deployment:
 
To install the app, follow the below steps
 
1. Edit the `opssight-cloud-auth-ecr.yaml` to set the ECR related secret values which is described in the above parameters section
1. Credential refresh interval by default 60 minutes. To change the default value, edit the `opssight-cloud-auth-ecr.yaml` environment variable `REFRESH_IN_MINUTES`
1. Execute the `opssight-cloud-auth-ecr.yaml` using `kubectl create -f opssight-cloud-auth-ecr.yaml`
 
GCR setup

Parameters:
 
The following parameters are driven through the app via Environment variables. Those environment variables are taken from the secret. Modify the `opssight-cloud-auth-gcr.yaml` to set those secrets. All the secret value should be base64 encoded (`echo -n "secret-key" | base64`)
* `application_default_credentials.json`: Google cloud credentials
  Execute `base64 -w 0 <<PATH_TO_CREDENTIALS_FILE>>/application_default_credentials.json` and copy the output to the `opssight-cloud-auth-gcr.yaml` secrets
* `GCR_URL`: Url for the Google cloud registry

Deployment:
 
To install the app, follow the below steps
 
1. Edit the `opssight-cloud-auth-gcr.yaml` to set the GCR related secret values which is described in the above parameters section
1. Credential refresh interval by default 60 minutes. To change the default value, edit the `opssight-cloud-auth-gcr.yaml` environment variable `REFRESH_IN_MINUTES`
1. Execute the `opssight-cloud-auth-gcr.yaml` using `kubectl create -f opssight-cloud-auth-gcr.yaml`