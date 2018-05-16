The Black Duck OpsSight Connector manages and annotates risks in cloud-native environments. 

It detects the addition of new pods and images introduced into a cluster.  

## OpsSight is based on Black Duck's platform for Kubernetes event monitoring and remediation

It publishes real-time metrics on the progress of scanning images and annotating/labelling them, so that from an operations perspective, you have a global view of your security auditing pipeline.  The OpsSight Connector is designed to be used in deep cohesion with the Black Duck Hub.

These developer docs go through some of the implementation and operation details of OpsSight to give administrators a comprehensive view of not only how to install OpsSight, but how to tune it, curate its results, and, potentially, even extend it to implement custom functionality or use logic custom to your data center.

## A pictorial overview of the Perceptor platform (OpsSight components shown in purple). 
![Opssight architecture (based on the Perceptor distributed platform for Kubernetes event monitoring and remediation)](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/perceptor-opssight.png)