# Welcome to the opssight-connector Developer's Guide (wiki)!

## In a hurry to try OpsSight ? 

If not, skip this section.  However, for those hungry to "just get started", here you go: 

- Clone this repo.
- cd to the install/ directory. 
- And run this command `./install.sh --hub-host 35.1.2.3 --hub-user sysadmin --hub-password bd1234 --hub-port 443 --hub-max-concurrent-scans 2 -M`

... (change the passwords and IP address as needed)...

- And you'll see something like this:

```
➜  kube git:(release-2.0.x) ✗ ./install.sh --hub-host 35.1.2.3 --hub-user sysadmin --hub-password bd1234 --hub-port 443 --hub-max-concurrent-scans 2 -M
Skipping prompts, --prompt was turned off.
namespace/blackduck-opssight created
serviceaccount/perceiver created
serviceaccount/perceptor-scanner created
serviceaccount/protoform created
pod/protoform created
secret/viper-secret created
configmap/protoform created
service/prometheus created
deployment.extensions/prometheus created
service/prometheus-metrics exposed
```

## For the rest of you who are not in a Hurry, who want to read about OpsSight, including how to installing it methodically, read on.

- This is a great place to *learn about and quickly get started with the OpsSight product* and its various configuration settings.   It also has a several *deep* articles about the theoretical and technological underpinnings of the OpsSight product and Kubernetes/Openshift ecosystems.
- Contact your Black Duck support team for *formal documentation* or specific questions.  
- If you're interested in contributing to this wiki, *create an issue* with your suggested articles/changes, and a maintainer will vet/incorporate them (and of course credit you for your generosity).
- Note that *if you're looking for information about OpsSight 1x*, you can find it here https://github.com/blackducksoftware/ose-scanner.

See the About page if you want to learn more about this product, and aren't quite sure who to ask.

## OpsSight Developer Documentation

**Introduction to OpsSight**

- [What OpsSight does, and why](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight:-What-is-OpsSight).  Reading time: 1 minute.

- [Understanding the OpsSight security model](https://github.com/blackducksoftware/opssight-connector/wiki/Opssight:-Security-ACLs-in-Openshift-and-Kubernetes). Reading time: 20 minutes.

- [Scanning targets and the understanding the Image Facade](https://github.com/blackducksoftware/opssight-connector/wiki/Container-types-and-scanning-targets)

**Installation**

- [Setting up the Hub for OpsSight](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight-Black-Duck-Hub-Installation-Guide). Reading time: 5 minutes.

- [Understanding Hub Persistent Storage](https://github.com/blackducksoftware/opssight-connector/wiki/Understanding-persistent-storage-for-the-Hub). Reading time: 10 minutes.

- [Pre-installation note on Release Candidates](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight:-Testing-a-release-candidate).  Reading time: 3 minutes.

- [Installing the OpsSight Connector Cloud Native components](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight-Connector-Installation-guide).  Reading time: 10 minutes.

- [Verifying your installation, and basic administration](https://github.com/blackducksoftware/opssight-connector/wiki/Opssight-Post-Installation-Guide).  Reading time: 3 minutes.

**Basic Administration**

- [The core components of OpsSight: Understanding the platform](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight-Core-Component-Descriptions). Reading time: 10 minutes.

- [Configuration of OpsSight](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight-Configuration-and-tuning-guide). Reading time: 5 minutes.

**Building your own distributed scanning platform on top of OpsSight**

- [Image Sources for OpsSight and how to modify them](https://github.com/blackducksoftware/opssight-connector/wiki/Opssight-Images).  Reading time: 1 minute.

- [Using Metrics for alerts, troubleshooting, and throughput analysis](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight-metrics-and-troubleshooting-guide). Reading time: 3 minutes.

- [Dealing with non-homogenous data center topologies](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight-Scanning-complex-data-center-zones-and-topologies.).  Reading time: 5 minutes.

- [Setting up an Ingress Controller for the Hub or OpsSight](https://github.com/blackducksoftware/opssight-connector/wiki/Setting-up-an-Ingress-Controller-for-the-Hub-or-OpsSight).  Reading time: 5 minutes.

- [Reasoning about the Hub at large scales](https://github.com/blackducksoftware/opssight-connector/wiki/Reasoning-about-the-Hub-at-large-scales). Reading time: 10 minutes.

- [Alternate OpsSite Deployment models](https://github.com/blackducksoftware/opssight-connector/wiki/Alternate-OpsSight-deployment-strategies.). Reading time: 5 minutes.

**About**

- [Contact the maintainers](https://github.com/blackducksoftware/opssight-connector/wiki/About). Reading time: 1 minute.

- [Request a feature, Share an idea, or Report a bug!](https://github.com/blackducksoftware/opssight-connector/wiki/OpsSight-Feature-Requests-and-Ideas).  Reading time: 1 minute.