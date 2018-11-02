# Current Buildcop: 

Micheal Hammer (as of 10/15/2018).

# New engineers on our perceptor team earn their stripes by being buildcop.

Many open source projects have a "build cop": Someone who doesn't own a particular part of the system, but rather, is capable of 'arresting' individual engineers on demand to make sure that the build and release automation continues to be unfettered.

# The blackduck operator upstream project has a build cop !

Buildcop make sure that the operator is supporting engineering units on a day to day basis and jobs are happy.  Sometimes the buildcop needs to triage work to individual engineers.

In other words, buildcop has emergency powers to interrupt anyone, doing anything, to make sure that automated testing never stops working.

# BuildCop notes:

- 11/2: Blackduck operator conformance test broke due to a bug in the hub-authentication container's contents. Diagnosed by noticing that the hub-authentication pod had a CrashLoopBackOff error. The logs for the pod showed that there was an authentication issue with the hub. (Ticket: https://jira.dc1.lan/browse/OPSSIGHT-480)

- 10/31: Blackduck operator conformance test broke due to insufficient resources in the cluster and Protoform causing a delay in creation of the namespace. Fix was to free resources by deleting old namespaces and restarting the Protoform pod. 

- 10/30: Blackduck operator conformance test broke because of image tag renaming in blackduck/hub saas-hub-stg registry migrations.  Fix was to make sure all images were pulling down properly by updating the blackduck operator's default CRD in our jenkins jobs.
