### Create the cluster and a service account
* Create the GKE cluster on https://console.cloud.google.com/ under "Kubernetes Engine" or figure out how to do it through gcloud
  * Most default cluster configuration values work for the setup, the values you usually want to adapt are:
     * Cluster basics tab:
        * Zone: usually you put it "close" to the storage element
     * Node pools:
        * Number of nodes and if you require autoscaling
        * Nodes: series, size of your nodes, boot disk size and special needs such as Local SSDs. You can also choose whether you want to use preemptible nodes.
* Create a service account in https://console.cloud.google.com/ under "IAM"
   * Under "Service Accounts" create a service account. A possible role is "Kubernetes Engine" > "Kubernetes Engine Developer". 
   * When the account is ready, create and download the key (a small json file). 
   * You can fine tune the permissions further through a custom role. As of today the required permissions are.
```
container.clusters.get
container.clusters.list
container.daemonSets.create
container.daemonSets.delete
container.daemonSets.get
container.daemonSets.list
container.events.list
container.jobs.create
container.jobs.delete
container.jobs.list
container.namespaces.create
container.nodes.get
container.nodes.list
container.persistentVolumeClaims.create
container.persistentVolumeClaims.list
container.persistentVolumes.create
container.persistentVolumes.list
container.pods.exec
container.pods.get
container.pods.getLogs
container.pods.list
container.secrets.create
container.secrets.list
container.secrets.update
container.serviceAccounts.create
container.storageClasses.create
resourcemanager.projects.get
```

### Get the kubeconfig file
* Install gcloud on the harvester host
* Log in the service account
```
gcloud auth activate-service-account --key-file <LOCATION OF THE SERVICE ACCOUNT KEY>
gcloud init --console-only
```
* Set where the kubeconfig file will be downloaded. If this variable points to an existing file, the configuration will be added!!!
```
export KUBECONFIG=<WHERE YOU WANT THE KUBECONFIG FILE>
gcloud container clusters get-credentials <YOUR CLUSTER NAME>
```

### Install CVMFS and Frontier on the cluster

* Currently the most stable solution is the PRP driver https://github.com/PanDAWMS/prp-osg-cvmfs. For GKE some configurations need are adapted under the gke branch. Follow the instructions on the README.txt
```
git clone https://github.com/PanDAWMS/prp-osg-cvmfs.git
cd prp-osg-cvmfs
git checkout gke
cd prp-osg-cvmfs/k8s/cvmfs
cat README.txt
```

* Run the test job at the end of the instructions to see CVMFS gets mounted on a pod. This test job simply sleeps so you can log in and look around a bit.
```
kubectl create -f test/test-job-cvmfs.yaml
kubectl get pods
NAME             READY   STATUS              RESTARTS   AGE
grid-job-wwrvz   0/1     ContainerCreating   0          6s
...
[root@aipanda169 test]# kubectl get pods
NAME             READY   STATUS    RESTARTS   AGE
grid-job-wwrvz   1/1     Running   0          115s
[root@aipanda169 test]# kubectl exec -it grid-job-wwrvz /bin/bash
[root@grid-job-wwrvz /]# cd /cvmfs/
atlas-condb.cern.ch/     atlas-nightlies.cern.ch/ atlas.cern.ch/           grid.cern.ch/            sft.cern.ch/
[root@grid-job-wwrvz /]# cd /cvmfs/atlas.cern.ch/
.cvmfsdirtab  repo/
[root@grid-job-wwrvz /]# cd /cvmfs/atlas.cern.ch/repo/
.images/            benchmarks/         containers/         sw/                 tools/
ATLASLocalRootBase/ conditions/         dev/                test                tutorials/
```
**The cluster is ready to be configured in the Harvester queue config file**

### Usual operations
#### Monitoring node preemptions
If you are using preemptible nodes, you can follow GCE preemption actions through Operations > Logging > Logs Explorer. Type in following query to see preemptions in your cluster:
```
resource.type="gce_instance"
protoPayload.methodName="compute.instances.preempted"
```
