# Test plan for OpsSight

### Minishift OCP compatibility test:
```
Download the latest openshift-cdk https://developers.redhat.com/products/cdk/hello-world/

Then enable OCP on it: minishift config set vm-driver virtualbox ; minishift setup-cdk

export MINISHIFT_USERNAME='<RED_HAT_USERNAME>'
export MINISHIFT_PASSWORD='<RED_HAT_PASSWORD>'
Now, you can start minishift start --ocp-tag=3.10.14

Clone the connector, and run git checkout release-2.0.x.

minishift ssh, then sudo su... At which point you can 'oc login', into localhost. Use credentials 'admin'/'admin'. Then it should allow you (since your root) to do:

/var/lib/minishift/bin/oc adm policy add-cluster-role-to-user cluster-admin developer

Which effectively makes your developer account an administrative one.
```
### KubeADM Compatibility test:

Kubeadm based 'real' clusters: These are 'real world' minimal featured scale clusters.

```
Blackduck has an internal vmware terraform recipe, in our kippernetes project.  Contact rrati@synopsys.com, our infrastructure lead, for details on how to use it to spin dynamic kubernetes clusters.
```

Skip to the Install section below !  Or read the following bikesheddery on why we dont spin up ephemeral openshift clusters anymore :).

## Single node openshift ansible cluster

This is rarely done, but something like this should work on a Centos or RHEL VM to make a single node openshift cluster. 
```
sudo yum update -y
sudo yum install -y centos-release-openshift-origin
sudo yum install -y wget git net-tools bind-utils iptables-services bridge-utils ntp docker
sudo yum install -y ansible
sudo systemctl start docker
git clone https://github.com/openshift/openshift-ansible
cd openshift-ansible
sudo ansible-playbook -i inventory/hosts.localhost playbooks/prerequisites.yml
sudo ansible-playbook -i inventory/hosts.localhost playbooks/deploy_cluster.yml
```

# Testing on other systems ?
- Openshift Origin: Up until opssight 2.0.3, origin was a test target.  However, given the increasingly complex nature of openshift installation in 3.10+ openshift-ansible doesn't lend itself to reproducible, automated installation in cloud environments:
 - Node labelling modifications which require re-defining entire node-group topologies for infra. 
 - Dependency on hostname <-> dns equivalence.
 - Moving targets with storage dependencies for ETCD. 
- GKE: Google's canonical kubernetes is a great target, but we dont require certification on it explicitly for QA, simply because we *constantly* developer test against it, so its always very well tested.

........... 

# Install

## Acquiring and testing a release candidate

Release candidates for the OpsSight Connector are automatically deployed nightly.  These may not contain all of the latest [Perceptor](https://github.com/blackducksoftware/perceptor) features, and are only updated in the source tree every few days (eventually, we hope to completely automate the flow of upstream->downstream bits - stay tuned).

In any case, if you follow the installation instructions, you can grab any release candidate by making sure that the image tags (json) file in your install tree ends in `-RC`.

For example, to test the 2.0.0-RC tagged images, you would make your image-registry.json file look like so:

```
$ cat image-registry.json
{
  "pod": [
    {
      "name": "pod-perceiver",
      "image": "opssight-pod-processor",
      "tag": "2.0.0-RC"
    },
    {
      "name": "perceptor",
      "image": "opssight-core",
      "tag": "2.0.0-RC"
    },
    {
      "name": "perceptor-imagefacade",
      "image": "opssight-image-getter",
      "tag": "2.0.0-RC"
    },
    {
      "name": "perceptor-scanner",
      "image": "opssight-scanner",
      "tag": "2.0.0-RC"
    },
    {
      "name": "perceptor-protoform",
      "image": "opssight-deployer",
      "tag": "2.0.0-RC"
    }
  ]
}
```

Note that for releases, you don't want to run an RC, but rather "latest", or a frozen version (i.e. 2.0.0).   Thus, this page really targets the developer community, our engineering partners, and QA.  End users should work with Black Duck support to make sure that they are always running the images which have been thoroughly tested and recommended in the current release cycle, and this generally means *not* running RC images in production.

## Automation of release candidate

The automation of the release candidate will follow this process:

![OpsSight Connector automation](https://github.com/blackducksoftware/opssight-connector/raw/master/docs/images/OpsSight-Connect-Automation.png)