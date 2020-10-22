### Setting up the CLI

Before you begin we need to create a service account with some more restricted access in the IAM Category. 
1. First create a new policy under "Policies". We have a eks administrator 
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "eksadministrator",
            "Effect": "Allow",
            "Action": "eks:*",
            "Resource": "*"
        }
    ]
}


in the AWS web interface under the IAM > Users category.
* Select the desired name, e.g. harvester
* Tick the box "Access Type": "Programmatic access"
* Att


In our experience the most straightforward way to manage EKS clusters is through command line rather than through the web interface. Download aws and eksctl through the official web (a useful tutorial can be found here https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eksctl.html)
```
aws configure
```
This command will ask you for the account credentials.

**TODO: Create a service account and document it**

### Create the cluster and other useful operations
* To create a new EKS cluster you need to install the eksctl command line tool. A sample command to generate the cluster is:
```
eksctl create cluster --name test1 --version 1.16 --region us-west-2 --nodegroup-name standard-workers --node-type t3.2xlarge --nodes 1 --nodes-min 1 --nodes-max 2 --managed --vpc-nat-mode Disable
```

We have not tried it, but it seems you can specify where to write directly the kubeconfig file once the cluster has been created with
```
--kubeconfig <PATH>
```

* Creating a new nodegroup in the cluster to change e.g. disk space
```
eksctl create nodegroup --cluster test1 --region us-west-2 --name workers-130GB --node-type t3.2xlarge --nodes 1 --nodes-min 1 --nodes-max 2 --managed --node-volume-size 130
```

* Adding a spot nodegroup. If you want it to use autoscaling first read this: https://docs.aws.amazon.com/eks/latest/userguide/cluster-autoscaler.html

```
[root@aipanda169 ~]# cat spot_nodegroups.yml
apiVersion: eksctl.io/v1alpha5
Kind: ClusterConfig
metadata:
    name: test1
    region: us-west-2
nodeGroups:
  - name: ng-capacity-optimized
    minSize: 1
    maxSize: 3
    volumeSize: 170
    instancesDistribution:
      maxPrice: 0.1
      instanceTypes: ["t3.2xlarge"] # At least one instance type should be specified
      onDemandBaseCapacity: 0
      onDemandPercentageAboveBaseCapacity: 0
      spotAllocationStrategy: "capacity-optimized"
    labels:
      lifecycle: Ec2Spot
      aws.amazon.com/spot: "true"
    tags:
      k8s.io/cluster-autoscaler/node-template/label/lifecycle: Ec2Spot

[root@aipanda169 ~]# eksctl create nodegroup -f spot_nodegroups.yml
...
```

* Changing the size of a nodegroup or deleting a nodegroup
```
eksctl scale nodegroup --cluster=test1 --name=ng-capacity-optimized --nodes-min=1 --nodes=1
eksctl delete nodegroup --cluster test1 workers-130GB
```
* Delete a cluster
```
eksctl delete cluster --region=us-west-1 --name=prod
```

### Get the kubeconfig file
```
export KUBECONFIG=<WHERE YOU WANT THE KUBECONFIG FILE>
aws eks --region us-west-2 update-kubeconfig --name test1
```
### Install CVMFS and Frontier on the cluster
Follow the CVMFS installation section [here](CVMFS-installation-on-K8s-clusters)

**The cluster is ready to be configured in the Harvester queue config file**