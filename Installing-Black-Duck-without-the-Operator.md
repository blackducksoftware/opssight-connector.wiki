## Introduction

Synopsys provides the **Synopsys Operator** to simplify the deployment of Black Duck software in Kubernetes and OpenShift clusters.  In adition to 
## Procedure

Although it is very complicated to install and run Black Duck without the operator, it is not impossible.  IF you want to run Black Duck on your cluster without the operator running on your cluster, you can do the following.

1) Pick a sandbox kubernetes environment.

On a Mac this can be as easy as `brew cask install minikube`, or you can run `minishift`.  These products run on any operating system: Windows, Mac, or Linux.  If you need a recommendation on how to set one up, contact Black Duck support,  or simply read kubernetes.io/docs/setup/minikube .

2) Run the blackduck operator on it.

Follow the directions as you normally would to install the operator, and then install a Black Duck instance.  Make sure your cluster has at least enough memory to provision postgres, and then wait for at least 2 pods to show up, some may be in a state of `Pending`.

3) Export your yaml artifacts.

Run `kubectl get deployments,secrets,configmap -o yaml -n jason-test --export=true > createme.yaml`.  

4) Run `kubectl create -f createme.yaml` on your cluster.

5) Exec into your postgres pod, and run the following SQL create script in your postgres database:

```
CREATE DATABASE bds_hub owner blackduck ;
CREATE DATABASE bds_hub_report owner blackduck;
CREATE DATABASE bdio owner blackduck;

CREATE USER blackduck_user;

CREATE USER blackduck_reporter;

\c bds_hub
CREATE EXTENSION pgcrypto;
CREATE SCHEMA st AUTHORIZATION blackduck;
GRANT USAGE ON SCHEMA st TO blackduck_user ;
GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA st TO blackduck_user;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA st to blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA st GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON TABLES TO blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA st GRANT ALL PRIVILEGES ON SEQUENCES TO blackduck_user;

\c bds_hub_report
GRANT SELECT ON ALL TABLES IN SCHEMA public TO blackduck_reporter;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO blackduck_reporter;
GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA public TO blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON TABLES TO blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON SEQUENCES TO blackduck_user;

\c bdio
GRANT ALL PRIVILEGES ON DATABASE bdio TO blackduck_user;
```
And finally, set passwords for your blackduck, and blackduck_users.  Replace the X's below with the default password you used when you installed the operator (note: this is input to the operator installation script which you ran).

```
ALTER USER blackduck SET PASSSWORD XXXXX
ALTER USER blackduck_user SET PASSSWORD XXXXX
```

