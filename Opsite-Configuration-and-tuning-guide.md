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
```
-p,--pod-perceiver,--no-pod-perceiver: Whether the pod perceiver is enabled. (on by default)
-i,--image-perceiver,--no-image-perceiver: Whether the image perceiver is enabled. (off by default)
-M,--prometheus-metrics,--no-prometheus-metrics: Whether the prometheus metrics is enabled. (off by default)
--private-registry: A private registry url you will need to pull images for scan. (default: [\"docker-registry.default.svc:5000\"]). eg. [\"docker-registry.default.svc:5000\", \"172.1.1.0:5000\"]
-t,--private-registry-token: A private registry token to have access to pull images  (default: 'perceptor-scanner-sa service account token')
-c,--container-registry: Base docker repo for the applicaition. (default: 'gcr.io')"
-I,--image-repository: Image repository for the applicaition. (default: 'gke-verification/blackducksoftware ')
-v,--default-container-version: Default container version (default: 'master')
-n,--pcp-namespace: The namespace perceptor containers run in. (default: 'bds-perceptor')
-U,--hub-user: hub user (default: 'sysadmin')
-W,--hub-password: hub password
-H,--hub-host: hub hostname  (default: 'nginx-webapp-logstash')
-P,--hub-port: hub port  (default: '8443')
-T,--hub-client-timeout-perceptor-seconds: hub client timeout for perceptor in seconds  (default: '5')
-s,--hub-client-timeout-scanner-seconds: hub client timeout for perceptor scanner in seconds  (default: '30')
-C,--hub-max-concurrent-scans: maximum scans at a time for the hub (default: '7')
-u,--container-default-cpu: All container's default cpu (default: '300m')
-m,--container-default-memory: All container's default memory (default: '1300Mi')
-l,--container-default-log-level: All container's default log level (default: 'info')
-d,--developer-mode,--no-developer-mode: Whether the developer mode is enabled. (off by default)
--prompt,--no-prompt: prompt for values rather then expecting them all at the command line (off by default)
```