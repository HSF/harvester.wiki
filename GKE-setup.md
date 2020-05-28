### Preliminaries
* Create the GKE cluster on https://console.cloud.google.com/ or figure out how to do it through gcloud
* Install gcloud on the harvester host

### Get the kubeconfig file
* Set where the kubeconfig file will be downloaded. If this variable points to an existing file, the configuration will be added!!!
```
export KUBECONFIG=/data/atlpan/k8_configs/CERN-EXTENSION_GKE_config
```
* Get the configuration for the new cluster
```
gcloud container clusters get-credentials cluster-1
Fetching cluster endpoint and auth data.
kubeconfig entry generated for cluster-1.
```

* Install the CVMFS csi driver on the cluster. I'm using my own fork https://github.com/fbarreir/cvmfs-csi with some fixes and adaptations for the Harvester-GKE exercise. There is currently upstream work going on to implement a helm chart.

```
[root@aipanda169 kubernetes]# kubectl create -f namespace.yaml
namespace/cvmfs created
[root@aipanda169 kubernetes]# kubectl create -f csi-attacher-rbac.yaml
clusterrole.rbac.authorization.k8s.io/cvmfs-external-attacher-runner created
clusterrolebinding.rbac.authorization.k8s.io/cvmfs-attacher-role created
serviceaccount/cvmfs-attacher created
[root@aipanda169 kubernetes]# kubectl create -f csi-provisioner-rbac.yaml
serviceaccount/cvmfs-csi-provisioner created
clusterrole.rbac.authorization.k8s.io/cvmfs-external-provisioner-runner created
clusterrole.rbac.authorization.k8s.io/cvmfs-external-provisioner-runner-rules created
clusterrolebinding.rbac.authorization.k8s.io/cvmfs-csi-provisioner-role created
role.rbac.authorization.k8s.io/cvmfs-external-provisioner-cfg created
rolebinding.rbac.authorization.k8s.io/cvmfs-csi-provisioner-role-cfg created
[root@aipanda169 kubernetes]# kubectl create -f csi-nodeplugin-rbac.yaml
serviceaccount/cvmfs-csi-nodeplugin created
clusterrole.rbac.authorization.k8s.io/cvmfs-csi-nodeplugin created
clusterrole.rbac.authorization.k8s.io/cvmfs-csi-nodeplugin-rules created
clusterrolebinding.rbac.authorization.k8s.io/cvmfs-csi-nodeplugin created
[root@aipanda169 kubernetes]# kubectl create -f csi-cvmfsplugin-attacher.yaml
service/csi-cvmfsplugin-attacher created
statefulset.apps/csi-cvmfsplugin-attacher created
[root@aipanda169 kubernetes]# kubectl create -f csi-cvmfsplugin-provisioner.yaml
service/csi-cvmfsplugin-provisioner created
deployment.apps/csi-cvmfsplugin-provisioner created
[root@aipanda169 kubernetes]# kubectl create -f csi-config-map.yaml
configmap/cvmfs-csi-config created
configmap/cvmfs-config created
[root@aipanda169 kubernetes]# kubectl create -f csi-cvmfsplugin.yaml
daemonset.apps/csi-cvmfsplugin created
[root@aipanda169 kubernetes]# kubectl create -f csi-sc-pvc.yaml
storageclass.storage.k8s.io/csi-cvmfs-atlas created
storageclass.storage.k8s.io/csi-cvmfs-sft created
storageclass.storage.k8s.io/csi-cvmfs-grid created
storageclass.storage.k8s.io/csi-cvmfs-atlas-condb created
storageclass.storage.k8s.io/csi-cvmfs-atlas-nightlies created
persistentvolumeclaim/csi-cvmfs-atlas-pvc created
persistentvolumeclaim/csi-cvmfs-sft-pvc created
persistentvolumeclaim/csi-cvmfs-grid-pvc created
persistentvolumeclaim/csi-cvmfs-atlas-condb-pvc created
persistentvolumeclaim/csi-cvmfs-atlas-nightlies-pvc created
```