# Prerequisites

 - a Kubernetes or OpenShift cluster
 - a correctly-configured `kubectl` or `oc` client (respectively) which is able to talk to the cluster with administrator credentials
 - a performant Black Duck Hub instance, which is accessible from the cluster.  Details on how to install an "Opsight compliant" hub are here: .

# Install Procedure

Opssight has an interactive installer which is self explanatory to run.

Note: Deploying a prometheus metrics master is highly recommended, but totally optional.  Its a great way to learn about OpsSight as well as to learn about your Black Duck Hub's performance.

The first step to install OpsSight Connector is to clone the repository from github

git clone https://github.com/blackducksoftware/opssight-connector

Inside the opssight-connector repository is an install directory, under which there are subdirectories kubernetes and openshift.  Go to the directory that corresponds to the cluster where the OpsSight Connector will be installed.

## Simple Install

The simplest way to install the OpsSight connector is to run the install script in interactive mode:

./install -prompt

This will start the OpsSight Connector installation process and prompt for 5 pieces of information:

- Hub Server Host
- Hub Server Port
- Hub User
- Hub User Password
- Maximum Number of Concurrent Scans

Once the above information is provided the installer will begin the installation process.