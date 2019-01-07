# The blackduck operator upstream project has a build cop !

# Current Buildcop(s): 

 - Michael Hammer (as of 10/15/2018)  
 - Vasiliy Sharapov (as of 12/15/2018)

# New engineers on our perceptor team earn their stripes by being buildcop.

Many open source projects have a "build cop": Someone who doesn't own a particular part of the system, but rather, is capable of 'arresting' individual engineers on demand to make sure that the build and release automation continues to be unfettered.

Buildcop makes sure that the operator supports engineering units on a day to day basis and jobs are happy.  Sometimes the buildcop needs to triage work to individual engineers.

In other words, buildcop has emergency powers to interrupt anyone, doing anything, to make sure that automated testing never stops working.

# Operator Builds

Buildcop continuously assesses the build operations to ensure that engineering units are receiving the attention they need. For example, due to the discovery of a issue in the hub, the frequency of build cop tests were increased and each test used the latest software. 

Currently a test is run twice a day with the successful software images from the previous day. This was determined to not be enough coverage by buildcop Mike Hammer. Tests are going to be run with updated images whenever a CI Test is successfully completed.

During a test, a hub is deployed using the Blackduck Operator and then torn down. 

# Basic rundown of detective procedure

1. Make sure you're not looking at some unrelated build, e.g:  
https://eng-jenkins-dev01.dc1.lan/job/Hub/job/Production/job/Master/job/Hub%20-%20CI/
2. Look at the console log, it may have an obvious issue immediately visible, but you'll probably need to dig deeper:
3. Log into the cluster
4. Check that the expected pods are there:  
`oc get pods -n $NS`  
5. Look at the aggregate event log:
`oc get events -n $NS`  
6. Diagnose any failing pods:  
`oc logs $POD -n $NS`  
`oc describe pod $POD -n $NS`

# BuildCop notes:

1/4: Blackduck conformance test failed due to postgres container getting status "ImagePullBackOff" from not being able to pull the image "registry.access.redhat.com/rhscl/postgresql-96-rhel7:1". Solution is unknown. The builds started performing normally after the weekend. We believe this may have been a network issue.

- 12/20: Blackduck conformance test failed due to registration being in use (allegedly):  
`Registration is in use by another system. Invalid system ID '\''0a-58-0a-83-00-90'\''` resolved by re-running.

- 12/15: Blackduck conformance test failed due to updating the operator for the SkyFire test. Old .yml files were not compatible with the new operator. Resolved the issue by updating the .yml files.

- 12/10: Test failed due to Jenkins build name exceeding jenkins' 63 character limit. Dana has temporarily changed this to "dana".

- 12/10: Hub was mistakenly patched to require authentication for /api/current-version (Ticket: https://jira.dc1.lan/browse/HUB-18024)

- 12/3: Blackduck conformance test failed to register with the Hub due to a 401 error (Unauthorized Access - Invalid Username or Password). 

- 11/25, 11/27, 11/28: Blackduck conformance test fails due to occasionally not being able to register with the Blackduck. The Blackduck Hub team has been notified of this issue through Ticket https://jira.dc1.lan/browse/HUB-17861?filter=-2 .

- 11/9: Blackduck conformance test broke due to a bug where the hub's webserver pod was not able to connect to the jobrunner service. The logs for the pod showed "nginx: [emerg] host not found in upstream "jobrunner" in /etc/nginx/nginx.conf:122". (Ticket: https://jira.dc1.lan/browse/HUB-17629)

- 11/6, 11/7: Blackduck conformance test broke due to failing to login to the cluster. This happens occasionally and is being looked into by IT. 

- 11/2: Blackduck operator conformance test broke due to a bug in the hub-authentication container's contents. Diagnosed by noticing that the hub-authentication pod had a CrashLoopBackOff error. The logs for the pod showed that there was an authentication issue with the hub. (Ticket: https://jira.dc1.lan/browse/OPSSIGHT-480)

- 10/31: Blackduck operator conformance test broke due to insufficient resources in the cluster and Protoform causing a delay in creation of the namespace. Fix was to free resources by deleting old namespaces and restarting the Protoform pod. 

- 10/30: Blackduck operator conformance test broke because of image tag renaming in blackduck/hub saas-hub-stg registry migrations.  Fix was to make sure all images were pulling down properly by updating the blackduck operator's default CRD in our jenkins jobs.
