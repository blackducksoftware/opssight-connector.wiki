**Opssight Configuration Overview**

The Opssite connector can be customized at every level.  Logging, memory usage, CPU, timeouts and other fields can be changed any time to tune it against your cluster.  When you first install Oppsight, reasonable defaults are picked for you, and taken in from your command line input.  Once Opssight is running, you can manually edit the ConfigMap entities for Opsight.  Each pod in Oppsight has its *own* ConfigMap, and understanding the configuration parameters, or playing with them in a toy cluster, can give you insight into how Opssight works, as well as how you might best setup or evolve your production cluster's configuration over time.

**Use cases for custom configuration**

Since major configuration isn't expected to be needed for most Oppsight users, we will highlight a few exceptions where "configuration hacking" might be a good idea:

- You are running opssight in a prototypical environment (i.e. minishift or minikube), and only want to scan a small number of images.
- You are running opssight with an extremely fast hub instance, an on premise KB, in the same cluster as Opsight, so you expect extremely fast performance, and aren't afraid to push PostgreSQL, the hub webapp, and Opsight-scanner pods to their performance limits.
- You are running on unusually large images, or you don't want to use the stock "image puller" (Image facade) and are providing your own.

**Ok... Shoe me the Knobs!!!**

The configuration knobs are listed below.  We expect that the defaults which are shipped will work reasonablby well in the following scenario:

- Your hub is performant, fast, and running in the same data center as Opssight.
- Your hub has at least 4 scanners, 4 jobbrunners, 32GB of memory (4 cores) for the webapp, 10GB of memory (2 or more cores) for Postgres.
- You have the correct user name, and password for your hub.
- You are not using your hub for other use cases, you are not manually deleting scans on your hub, and you are not continuously restarting or rescheduling your hub (i.e. it is stable for several hours at a time).

That said, deviating from the norm is expected, given that no two data centers are the same.  Opssight is resilient enough to adjust and restart.  All configuration is injected via configmaps, and you can fine tune those configmaps after installation, and bounce pods as needed.  

Changing these settings is only for advanced users, consult with blackduck support if you have any questions!

**Knobs**

--- senthil ---- 