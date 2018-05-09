The Black Duck OpsSight Connector - manages and annotates risks in cloud native environments. 

It detects the addition of new pods and images introduced into a cluster.  

## Opssight is based on Blackduck's platform for kubernetes event monitoring and remediation)

It publishes real-time metrics on the progress of scanning images and annotating/labelling them, so that from an operations perspective, you have a global view of your security auditing pipeline.  The OpsSight connector is designed to be used in deep cohesion with the BlackDuck Hub.

These developer docs go through some of the implementation and operation details of OpsSight to give administrators a comprehensive view of not only how to install OpsSight, but how to tune it, curate its results, and, potentially, even extend it to implement custom functionality or use logic custom to your data center.

## An pictoral overview of the Perceptor platform (Opssight components shown in purple). 
![Opssight architecture (based on the Perceptor distributed platform for kubernetes event monitoring and remediation)](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/perceptor-opssight.png)