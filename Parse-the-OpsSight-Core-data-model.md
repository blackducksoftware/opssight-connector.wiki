# How to parse the OpsSight Core data model

Opssight can be used to rapidly obtain a large segment of your vulnerability data, across your entire data center, by parsing the perceptor data model, which is served as an API resource.  

In this page, we'll walk through a simple 'cut and paste' example script which can rapidly aggregate all your vulnerability data, without needing to log into the hub.  Make sure you install [jq] first if you haven't already (https://github.com/stedolan/jq/wiki/Installation) if you need help (on OS X, you can easily just use `brew install jq`).

```
#!/bin/bash

# This script takes a 'lambda' as an argument.
# Send a bash snippet that provides the data model, i.e. 
# example: opssight-parse.sh "curl http://opsight-core:80"
# example: curl http://opsight-core:80 > /tmp/vulns ; opssight-parse.sh "cat /tmp/vulns"

CMD=$1
if [[ "$CMD" == "" ]]; then
	echo "Please provide the opssight-core URL."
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


## Details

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