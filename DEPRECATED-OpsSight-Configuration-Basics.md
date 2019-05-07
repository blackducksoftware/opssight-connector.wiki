## Overview

The OpsSight Connector can be customized in many ways. Logging, memory usage, CPU, timeouts and other parameters can be changed any time to tune OpsSight for your cluster. When you first install OpsSight, reasonable defaults are picked for you, and taken in from your command-line input. Once OpsSight is running, you can manually edit the ConfigMap entities for OpsSight. Each pod in OpsSight has its *own* ConfigMap, and understanding the configuration parameters, or playing with them in a test cluster, can give you insight into how OpsSight works, as well as how you might best set up or evolve your production cluster's configuration over time.

## Use cases

Since major configuration isn't expected to be needed for most OpsSight users, we will highlight a few exceptions where "configuration hacking" might be a good idea:

- You are running OpsSight in a prototypical environment (i.e. minishift or minikube), and only want to scan a small number of images
- You are running OpsSight with an extremely fast Black Duck instance, an on-premises KB, in the same cluster as OpsSight, so you expect extremely fast performance, and aren't afraid to push PostgreSQL, the Hub webapp, and OpsSight-scanner pods to their performance limits
- You are running on unusually large images, or you don't want to use the stock "image getter" (Image facade) and are providing your own

## Using the defaults

The configuration defaults will work reasonably well in the following scenario:

- Your Black Duck instance is performant, fast, and running in the same data center as the OpsSight Connector
- Your Hub has at least 4 scanners, 4 jobrunners, 32GB of memory (4 cores) for the webapp, 10GB of memory (2 or more cores) for Postgres
- You have the correct user name, and password for your Black Duck instance
- You are not using Black Duck for other use cases.  For example, you are not manually deleting scans, and you are not continuously restarting or rescheduling Black Duck (i.e. it is stable for several hours at a time).

That said, deviating from the norm is expected, given that no two data centers are the same.  OpsSight is resilient enough to adjust and restart.  All configuration is injected via ConfigMaps, and you can fine tune those ConfigMaps after installation, and bounce pods as needed.  

## Making Configuration Changes

See the [[OpsSight Configuration Parameters]] page for a discussion of how to modify your configuration.