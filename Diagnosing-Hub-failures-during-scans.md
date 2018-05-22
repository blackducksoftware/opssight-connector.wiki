# There are various reasons a scan can fail when you are running OpsSight, most of which have an easy fix.

## 1) Your Jobrunners can't connect to the KB.

In this case, if you haven't set your `HUB_PROXY_HOST`, `HUB_PROXY_PORT`, and `HUB_PROXY_SCHEME=https` (usually) variables for the jobrunner, webapp, registration, and authentication containers, some connectivity to the blackduck knowledge base isnt working.  

You'll be able to see these errors in the jobrunner logs (And you'll see error notices in the scans page as well).

## 2) You see 500 errors when you run hub-detect, iscan, or inside of you're opssite scan clients.

500 errors mean, typically, that the scan was able to hit our hub-nginx service, but that the scan wasn't able to be picked up by the hub-scan services.  If you're hub is healthy, and you get a 500 scan error, make sure that your hub-scan pods are healthy.  Sometimes, this can be caused by an overaggressive liveness check, which isn't properly tuned for your cluster.

*liveness and readiness*

In kubernetes, liveness checks in the hub can cause containers to prematurely restart.  This is often the case on oversubscribed clusters, where it might take a while for scan containers to come up.  To remedy this, set the initialization time for your liveness checks to something lenient, i.e. 480 seconds.

*hub scan or jobrunner pods stuck in the pending state*

In this case, its likely that there simply arent enough resources on your cluster to run Opssite.  You need at least one functioning hub-scan and jobrunner pod in order to complete an end to end scan, so ask your administrator to increase your cluster's memory/CPU bandwidth, and or to *taint* a node for blackduck, so that you don't have to compete with other apps in the same cluster.

## 3) External database passwords, secrets.

If at any time the credentials to your postgres instance changes, you'll need to make sure to update all the (two) secrets for it.  You will see lots of error logs in the webapp, jobrunner, and hub-scan services mentioning that JDBC failures to connect have occured.  Updating the secrets should automatically fix the problem once the containers restarts.
