# This page should be considered obsolete in November 15th, 2018 :).

** Some tomcat configurations don't like ipv6  being disabled out of the box **

The blackduck hub recently has updated our tomcat images so that they are happy without ipv6 enablement.  This is a small patch with a couple of minor yaml modifications, and the CRD for creation is below. 

** Note this is not released yet **

The containers referenced herein aren'tin an official release, and really are only for POCs or customers wanting to experiment with the 'latest' ipv6 changes.

There are (unreleased) containers which can be run which support IPv6 addresses.  As a convenience for customers that want to try these and validate their production readiness for clusters which disable IPv6.

 
```
{
        "apiVersion": "synopsys.com/v1",
        "kind": "Hub",
        "metadata": {
                "clusterName": "",
                "name": "hub-test-a"
        },
        "spec": {
                "namespace": "hub-test-a",
                "backupSupport": "No",
                "certificateName": "default",
                "environs": [
                        {
                                "key": "IPV4_ONLY",
                                "value": "1"
                        },
                        {
                                "key": "BLACKDUCK_HUB_SERVER_ADDRESS",
                                "value": "0.0.0.0"
                        }
                ],
                "dbPrototype": "empty",
                "dockerRegistry": "gcr.io",
                "dockerRepo": "saas-hub-stg/blackducksoftware",
                "hubVersion": "2018.11.0",
                "flavor": "small",
                "hubType": "worker",
                "imagePrefix": "blackduck",
                "imageTagMap": {
                        "authentication": "2018.11.0",
                        "cfssl": "1.0.0",
                        "documentation": "2018.11.0",
                        "hub-authentication": "2018.11.0",
                        "hub-scan": "2018.11.0",
                        "jobrunner": "2018.11.0",
                        "logstash": "1.0.0",
                        "nginx": "1.0.0",
                        "postgres": "1.0.0",
                        "registration": "2018.11.0",
                        "scan": "2018.11.0",
                        "solr": "1.0.0",
                        "webapp": "2018.11.0",
                        "webserver": "1.0.0",
                        "zookeeper": "1.0.0"
                }
        }
}
```

Thanks to Jason and our pivotal partners for helping us test this !