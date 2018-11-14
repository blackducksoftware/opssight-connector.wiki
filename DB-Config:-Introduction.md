# Introduction

The results of OpsSight's security scans are stored in two places:
* In labels and annotations in the cluster itself
* In your Black Duck instance

Labels and Annotations are managed by the "etcd" component of your cluster, and require no Black Duck-specific configuration.  Your Black Duck instance, however, also stores scan results, and there are several approaches you can take to storing this data:
1. No persistent DB storage or backup ("emptyDir")
1. No persistent DB storage, but periodically backup DB dumps to a persistent volume
1. Create a persistent volume for the Black Duck postgres instance
1. Use an external database, with its own persistent storage

For temporary installations, evaluations, proof-of-concepts, and non-production deployments, having no persistent DB storage ("emptyDir") should suffice.  This is the simplest configuration, and also has good performance.  Even if the Black Duck Postgres database container is lost, annotations and labels will persist in the cluster.

Periodic database backups provide the same high performance as the previous option (no persistent storage), but with the ability to restore the Postgres database in the event the database container is lost.  This option is discussed in the topic [[DB Config: DB Backups]].

Using a persistent volume provides immediate recovery in the event the database container is lost.  The cost is potentially reduced performance, and also, the need to properly configure and maintain the persistent volume claim. This option is discussed in the topic [[DB Config: Persistent Storage]].

Configuration of an external database is discussed in the topic [[DB Config: External Databases]].