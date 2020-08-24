```
eksctl create cluster --name test1 --version 1.16 --region us-west-2 --nodegroup-name standard-workers --node-type t3.2xlarge --nodes 1 --nodes-min 1 --nodes-max 2 --managed --vpc-nat-mode Disable
```