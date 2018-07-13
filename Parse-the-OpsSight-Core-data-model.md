# How to parse the OpsSight Core data model

In order to view the scan status and the information about each pod in the cluster, run the below script and redirect to a file.

## Pre-requisite

`jq` to be installed. It can be installed using the instructions over [here](https://github.com/stedolan/jq/wiki/Installation)

## Usage of the file

Copy the below script and save it in .sh file format. Make sure to provide the execute access to the .sh saved file. 

The inputs to the file are
  * Command to read the OpsSight core model 
    * Provide either
      * Curl command to opssight-core model e.g. "curl https://opssight-core:3001/model"
      * File name of the saved OpsSight core model e.g. "cat OPSSIGHT_CORE_MODEL"
  * Hub external host 
    * During installation, if the hub host is given as "webserver", then make sure that pass the external hub host to the script, so that the script can automatically convert and provide the external project versions component url)

In anyone of the following ways, you can execute the file
- ./parse-opssight-model.sh "curl https://opssight-core:3001/model" "EXTERNAL_HUB_HOST"
- ./parse-opssight-model.sh "cat OPSSIGHT_CORE_MODEL" "EXTERNAL_HUB_HOST"
- ./parse-opssight-model.sh "curl https://opssight-core:3001/model" 
- ./parse-opssight-model.sh "cat OPSSIGHT_CORE_MODEL"

```
#!/bin/bash

CMD=$1
if [[ "$CMD" == "" ]]; then
	echo "Please provide the opssight-core data model curl command or the file name to parse"
	exit 1
fi

# During installation, if the hub host is given as "webserver", then make sure that pass the external hub host to the script
#So that the script will automatically convert and provide the real project versions component url

HUB_URL=$2
HUB_URL=$(echo $HUB_URL | sed -e 's/\\/\\\\/g; s/\//\\\//g; s/&/\\\&/g')

for pod in $($CMD | jq -r '.Pods' | jq -c '.[]'); do
	_pod() {
		echo ${pod} | jq -r ${1}
	}

	for container in $(echo ${pod} | jq -r '.Containers' | jq -c '.[]'); do
		_container() {
			echo ${container} | jq -r ${1}
		}

		image=$(cat opsight-out | jq '.Images' | jq -c --arg SHA "$(_container '.Image.Sha')" '.[$SHA]')

		_image() {
			echo ${image} | jq -c ${1}
		}

		hubUrl=$(_image '.ScanResults.ComponentsHref')

		if [[ $hubUrl = *"/webserver/"* && "$2" == "" ]]; then
  		echo "During installation, the hub host is provided as webserver. Please provide the external hub host to access the Black Duck Hub projects......"
			exit 1
		fi

		hubUrl=$(echo $hubUrl | sed "s/\/webserver\//\/$HUB_URL\//g")
		echo "Name: $(_pod '.Name'), Namespace: $(_pod '.Namespace'), Image: $(_container '.Image.Name'), SHA: $(_container '.Image.Sha'), ScanStatus: $(_image '.ScanStatus'), HubUrl: $hubUrl, PolicyStatus: $(_image '.ScanResults.PolicyStatus.OverallStatus'), PolicyViolationCount: $(_image '.ScanResults.PolicyStatus.ComponentVersionStatusCounts'), VulnerabilityHighCount: $(_image '.ScanResults.RiskProfile.Categories.VULNERABILITY.StatusCounts')"
	done
done

exit 0
```