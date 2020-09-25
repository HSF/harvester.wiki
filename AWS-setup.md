To create a new EKS cluster
```
eksctl create cluster --name test1 --version 1.16 --region us-west-2 --nodegroup-name standard-workers --node-type t3.2xlarge --nodes 1 --nodes-min 1 --nodes-max 2 --managed --vpc-nat-mode Disable
```

If you need to create a new nodegroup in the cluster to change e.g. disk space
```
eksctl create nodegroup --cluster test1 --region us-west-2 --name workers-130GB --node-type t3.2xlarge --nodes 1 --nodes-min 1 --nodes-max 2 --managed --node-volume-size 130
```

Adding a spot nodegroup

If you want autoscaling first read this: https://docs.aws.amazon.com/eks/latest/userguide/cluster-autoscaler.html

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
[ℹ]  eksctl version 0.22.0
[ℹ]  using region us-west-2
[ℹ]  will use version 1.16 for new nodegroup(s) based on control plane version
[ℹ]  4 existing nodegroup(s) (standard-workers,workers-120GB,workers-130GB,workers-170GB) will be excluded
[ℹ]  nodegroup "ng-capacity-optimized" will use "ami-02b73604aad3f32f1" [AmazonLinux2/1.16]
[ℹ]  1 nodegroup (ng-capacity-optimized) was included (based on the include/exclude rules)
[ℹ]  combined exclude rules: standard-workers,workers-120GB,workers-130GB,workers-170GB
[ℹ]  no nodegroups present in the current set were excluded by the filter
[ℹ]  will create a CloudFormation stack for each of 1 nodegroups in cluster "test1"
[ℹ]  2 sequential tasks: { fix cluster compatibility, 1 task: { 1 task: { create nodegroup "ng-capacity-optimized" } } }
[ℹ]  checking cluster stack for missing resources
[ℹ]  cluster stack has all required resources
[ℹ]  building nodegroup stack "eksctl-test1-nodegroup-ng-capacity-optimized"
[ℹ]  deploying stack "eksctl-test1-nodegroup-ng-capacity-optimized"
```

Changing the size of a nodegroup
```
[root@aipanda169 ~]# eksctl scale nodegroup --cluster=test1 --name=ng-capacity-optimized --nodes-min=1 --nodes=1
```