**OpsSight Configuration Overview**

The OpsSight connector can be customized at every level.  Logging, memory usage, CPU, timeouts and other fields can be changed any time to tune it against your cluster.  When you first install OpsSight, reasonable defaults are picked for you, and taken in from your command line input.  Once OpsSight is running, you can manually edit the ConfigMap entities for OpsSight.  Each pod in OpsSight has its *own* ConfigMap, and understanding the configuration parameters, or playing with them in a toy cluster, can give you insight into how OpsSight works, as well as how you might best setup or evolve your production cluster's configuration over time.

**Use cases for custom configuration**

Since major configuration isn't expected to be needed for most OpsSight users, we will highlight a few exceptions where "configuration hacking" might be a good idea:

- You are running OpsSight in a prototypical environment (i.e. minishift or minikube), and only want to scan a small number of images.
- You are running OpsSight with an extremely fast hub instance, an on premise KB, in the same cluster as OpsSight, so you expect extremely fast performance, and aren't afraid to push PostgreSQL, the hub webapp, and OpsSight-scanner pods to their performance limits.
- You are running on unusually large images, or you don't want to use the stock "image getter" (Image facade) and are providing your own.

**Ok... Shoe me the Knobs!!!**

The configuration knobs are listed below.  We expect that the defaults which are shipped will work reasonablby well in the following scenario:

- Your hub is performant, fast, and running in the same data center as OpsSight.
- Your hub has at least 4 scanners, 4 jobrunners, 32GB of memory (4 cores) for the webapp, 10GB of memory (2 or more cores) for Postgres.
- You have the correct user name, and password for your hub.
- You are not using your hub for other use cases, you are not manually deleting scans on your hub, and you are not continuously restarting or rescheduling your hub (i.e. it is stable for several hours at a time).

That said, deviating from the norm is expected, given that no two data centers are the same.  OpsSight is resilient enough to adjust and restart.  All configuration is injected via configmaps, and you can fine tune those configmaps after installation, and bounce pods as needed.  

Changing these settings is only for advanced users, consult with blackduck support if you have any questions!

**Knobs**

_**CPU usage**_

Each container in a pod can specify the amount of CPU it requests on a node. The scheduler uses CPU requests to find a node with an appropriate fit for a container. The default CPU request is 300 Millicore. If the cluster is having 100's of nodes, then increase the number of CPU cores to make the OpsSight perform fast in identifying and processing the images/pods. While initializing the container, in case of any issue related to CPU usage, reduce the default CPU parameter of _'viper-input'_ config map in _'blackduck-opssight'_ project. In the next restart, the containers will automatically get fixed.

_**Memory usage**_

By default, a container is able to consume as much memory on the node as possible. In order to improve placement of pods in the cluster, specify the amount of memory required for a container to run. The default Memory request is 1.3G. If _'opssight-scanner'_ needs to scan more than 5GB size of image, then increase the memory of the _'opssight-scanner'_ container and delete all those associated pods to rescale. While initializing the container, in case of any issue related to memory usage, modify the default memory parameter of _'viper-input'_ config map in _'blackduck-opssight'_ project. In the next restart, the containers will automatically get fixed. 

_**Log Level**_

The default Log level is _'info'_. 
In order to better understand the workflow or to debug the issue, change the Log level to _'debug'_ in all config maps and restart all pods. 

_**Hub Client Timeout of opssight-core container**_

The default Hub client timeout to talk with the Hub API is _'120 seconds'_. 
If the Black Duck Hub is in different data center, there is a scenario where each connection might take more time to retrieve the response or sometimes the client timeout issue may occur due to the starvation of Postgres database, restart the _'webapp'_ container in Black Duck Hub could fix this issue. In case of any errors related to client timeout in _'opssight-core'_ container log, then increase the Hub client timeout of _'perceptor-config'_ config map in _'blackduck-opssight'_ project and delete the _'opssight-core'_ pod.

_**Hub Client Timeout of opssight-scanner container**_

The default Hub client timeout to download the scan client is _'120 seconds'_.  
If the Black Duck Hub is in different data center, there is a scenario where each connection might take more time to download the scan client. In case of any errors related to client timeout in _'opssight-scanner'_ container log, then increase the Hub client timeout of _'perceptor-scanner-config'_ config map in _'blackduck-opssight'_ project and delete the _'opssight-scanner'_ pod.

_**Concurrent scan limit**_

The default concurrent scan limit is _'7'_. 
* In case of any slow Hub or more scans are in error state in Black Duck Hub, reduce the number of concurrent scan in _'viper-config'_ config map to ensure the scans are completing successfully. 
* In case of highly performing Black Duck Hub (Hub with at least 4 scanners, 4 jobrunners, 32GB of memory (4 cores) for the webapp, 10GB of memory (2 or more cores) for Postgres), increase the number of concurrent scan in _'viper-config'_ config map to see the highly performing OpsSight solution

_**OpenShift Internal Docker Registry**_

The _'opssight-image-getter'_ (privileged container) can pull any images that are not restricted. It can also able to pull images that are listed in this internal Docker registry parameter. 
_Note:_ It will use Docker username as _'admin'_ and password as _'perceptor-scanner-sa'_ service account secret. 
