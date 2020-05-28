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

### Install the CVMFS csi driver

* I'm using my own fork https://github.com/fbarreir/cvmfs-csi with some fixes and adaptations for the Harvester-GKE exercise. There is currently upstream work going on to implement a helm chart.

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

* Run a tes tjob to see CVMFS gets mounted. It simply sleeps so you can log in and look around a bit.
```
[root@aipanda169 test]# cat test-pod-cvmfs.yaml
---
apiVersion: batch/v1
kind: Job
metadata:
  name: grid-job
spec:
  ttlSecondsAfterFinished: 172800
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: atlas-grid-centos7
          image: atlasadc/atlas-grid-centos7
          command: [ "/bin/bash", "-c", "--" ]
          args: [ "while true; do sleep 30; done;" ]
          volumeMounts:
            - name: atlas
              mountPath: /cvmfs/atlas.cern.ch
            - name: atlas-condb
              mountPath: /cvmfs/atlas-condb.cern.ch
            - name: atlas-nightlies
              mountPath: /cvmfs/atlas-nightlies.cern.ch
            - name: sft
              mountPath: /cvmfs/sft.cern.ch
            - name: grid
              mountPath: /cvmfs/grid.cern.ch
      volumes:
        - name: atlas
          persistentVolumeClaim:
            claimName: csi-cvmfs-atlas-pvc
            readOnly: true
        - name: atlas-condb
          persistentVolumeClaim:
            claimName: csi-cvmfs-atlas-condb-pvc
            readOnly: true
        - name: atlas-nightlies
          persistentVolumeClaim:
            claimName: csi-cvmfs-atlas-nightlies-pvc
            readOnly: true
        - name: sft
          persistentVolumeClaim:
            claimName: csi-cvmfs-sft-pvc
            readOnly: true
        - name: grid
          persistentVolumeClaim:
            claimName: csi-cvmfs-grid-pvc
            readOnly: true
[root@aipanda169 test]# kubectl create -f test-pod-cvmfs.yaml
job.batch/grid-job created
```
* Looking around...
```
[root@aipanda169 test]# kubectl create -f test-pod-cvmfs.yaml
job.batch/grid-job created
[root@aipanda169 test]# kubectl get pods
NAME             READY   STATUS              RESTARTS   AGE
grid-job-wwrvz   0/1     ContainerCreating   0          6s
...
[root@aipanda169 test]# kubectl get pods
NAME             READY   STATUS    RESTARTS   AGE
grid-job-wwrvz   1/1     Running   0          115s
[root@aipanda169 test]# kubectl exec -it grid-job-wwrvz /bin/bash
[root@grid-job-wwrvz /]#
[root@grid-job-wwrvz /]#
[root@grid-job-wwrvz /]#
[root@grid-job-wwrvz /]#
[root@grid-job-wwrvz /]# cd /cvmfs/
atlas-condb.cern.ch/     atlas-nightlies.cern.ch/ atlas.cern.ch/           grid.cern.ch/            sft.cern.ch/
[root@grid-job-wwrvz /]# cd /cvmfs/atlas.cern.ch/
.cvmfsdirtab  repo/
[root@grid-job-wwrvz /]# cd /cvmfs/atlas.cern.ch/repo/
.images/            benchmarks/         containers/         sw/                 tools/
ATLASLocalRootBase/ conditions/         dev/                test                tutorials/
```