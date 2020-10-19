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

* Run a test job to see CVMFS gets mounted. It simply sleeps so you can log in and look around a bit.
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

```
[root@aipanda169 k8_configs]# kubectl describe nodes
Name:               gke-cluster-1-default-pool-d93b24f9-795t
Roles:              <none>
Labels:             beta.kubernetes.io/arch=amd64
                    beta.kubernetes.io/fluentd-ds-ready=true
                    beta.kubernetes.io/instance-type=n1-standard-1
                    beta.kubernetes.io/os=linux
                    cloud.google.com/gke-nodepool=default-pool
                    cloud.google.com/gke-os-distribution=cos
                    cloud.google.com/gke-preemptible=true
                    failure-domain.beta.kubernetes.io/region=europe-west1
                    failure-domain.beta.kubernetes.io/zone=europe-west1-b
                    kubernetes.io/arch=amd64
                    kubernetes.io/hostname=gke-cluster-1-default-pool-d93b24f9-795t
                    kubernetes.io/os=linux
Annotations:        container.googleapis.com/instance_id: 327734095926637895
                    csi.volume.kubernetes.io/nodeid: {"cvmfs.csi.cern.ch":"gke-cluster-1-default-pool-d93b24f9-795t"}
                    node.alpha.kubernetes.io/ttl: 0
                    volumes.kubernetes.io/controller-managed-attach-detach: true
CreationTimestamp:  Thu, 28 May 2020 19:08:44 +0000
Taints:             <none>
Unschedulable:      false
Lease:
  HolderIdentity:  gke-cluster-1-default-pool-d93b24f9-795t
  AcquireTime:     <unset>
  RenewTime:       Thu, 28 May 2020 20:24:38 +0000
Conditions:
  Type                          Status  LastHeartbeatTime                 LastTransitionTime                Reason                          Message
  ----                          ------  -----------------                 ------------------                ------                          -------
  CorruptDockerOverlay2         False   Thu, 28 May 2020 20:24:33 +0000   Thu, 28 May 2020 19:08:46 +0000   NoCorruptDockerOverlay2         docker overlay2 is functioning properly
  FrequentUnregisterNetDevice   False   Thu, 28 May 2020 20:24:33 +0000   Thu, 28 May 2020 19:08:46 +0000   NoFrequentUnregisterNetDevice   node is functioning properly
  FrequentKubeletRestart        False   Thu, 28 May 2020 20:24:33 +0000   Thu, 28 May 2020 19:08:46 +0000   NoFrequentKubeletRestart        kubelet is functioning properly
  FrequentDockerRestart         False   Thu, 28 May 2020 20:24:33 +0000   Thu, 28 May 2020 19:08:46 +0000   NoFrequentDockerRestart         docker is functioning properly
  FrequentContainerdRestart     False   Thu, 28 May 2020 20:24:33 +0000   Thu, 28 May 2020 19:08:46 +0000   NoFrequentContainerdRestart     containerd is functioning properly
  KernelDeadlock                False   Thu, 28 May 2020 20:24:33 +0000   Thu, 28 May 2020 19:08:46 +0000   KernelHasNoDeadlock             kernel has no deadlock
  ReadonlyFilesystem            False   Thu, 28 May 2020 20:24:33 +0000   Thu, 28 May 2020 19:08:46 +0000   FilesystemIsNotReadOnly         Filesystem is not read-only
  NetworkUnavailable            False   Thu, 28 May 2020 19:08:44 +0000   Thu, 28 May 2020 19:08:44 +0000   RouteCreated                    NodeController create implicit route
  MemoryPressure                False   Thu, 28 May 2020 20:24:03 +0000   Thu, 28 May 2020 19:08:44 +0000   KubeletHasSufficientMemory      kubelet has sufficient memory available
  DiskPressure                  False   Thu, 28 May 2020 20:24:03 +0000   Thu, 28 May 2020 19:08:44 +0000   KubeletHasNoDiskPressure        kubelet has no disk pressure
  PIDPressure                   False   Thu, 28 May 2020 20:24:03 +0000   Thu, 28 May 2020 19:08:44 +0000   KubeletHasSufficientPID         kubelet has sufficient PID available
  Ready                         True    Thu, 28 May 2020 20:24:03 +0000   Thu, 28 May 2020 19:08:44 +0000   KubeletReady                    kubelet is posting ready status. AppArmor enabled
Addresses:
  InternalIP:   10.132.0.11
  ExternalIP:   34.78.174.85
  InternalDNS:  gke-cluster-1-default-pool-d93b24f9-795t.europe-west1-b.c.atlas-gke-evaluation.internal
  Hostname:     gke-cluster-1-default-pool-d93b24f9-795t.europe-west1-b.c.atlas-gke-evaluation.internal
Capacity:
  attachable-volumes-gce-pd:  127
  cpu:                        1
  ephemeral-storage:          36937420Ki
  hugepages-2Mi:              0
  memory:                     3785940Ki
  pods:                       110
Allocatable:
  attachable-volumes-gce-pd:  127
  cpu:                        940m
  ephemeral-storage:          12566689736
  hugepages-2Mi:              0
  memory:                     2700500Ki
  pods:                       110
System Info:
  Machine ID:                 dc05232d888a24c17a5f735b6287e7d8
  System UUID:                dc05232d-888a-24c1-7a5f-735b6287e7d8
  Boot ID:                    77583bb1-821c-43e9-b58c-6d903b106eec
  Kernel Version:             4.19.104+
  OS Image:                   Container-Optimized OS from Google
  Operating System:           linux
  Architecture:               amd64
  Container Runtime Version:  docker://19.3.1
  Kubelet Version:            v1.15.11-gke.13
  Kube-Proxy Version:         v1.15.11-gke.13
PodCIDR:                      10.60.0.0/24
ProviderID:                   gce://atlas-gke-evaluation/europe-west1-b/gke-cluster-1-default-pool-d93b24f9-795t
Non-terminated Pods:          (16 in total)
  Namespace                   Name                                                         CPU Requests  CPU Limits  Memory Requests  Memory Limits  AGE
  ---------                   ----                                                         ------------  ----------  ---------------  -------------  ---
  cvmfs                       csi-cvmfsplugin-attacher-0                                   0 (0%)        0 (0%)      0 (0%)           0 (0%)         48m
  cvmfs                       csi-cvmfsplugin-pphdn                                        0 (0%)        0 (0%)      0 (0%)           0 (0%)         47m
  cvmfs                       csi-cvmfsplugin-provisioner-764475779d-bkt49                 0 (0%)        0 (0%)      0 (0%)           0 (0%)         47m
  cvmfs                       csi-cvmfsplugin-provisioner-764475779d-krzgg                 0 (0%)        0 (0%)      0 (0%)           0 (0%)         47m
  cvmfs                       csi-cvmfsplugin-provisioner-764475779d-s7vbl                 0 (0%)        0 (0%)      0 (0%)           0 (0%)         47m
  kube-system                 event-exporter-v0.3.0-5cd6ccb7f7-5gph4                       0 (0%)        0 (0%)      0 (0%)           0 (0%)         76m
  kube-system                 fluentd-gcp-scaler-6855f55bcc-nrhjx                          0 (0%)        0 (0%)      0 (0%)           0 (0%)         76m
  kube-system                 fluentd-gcp-v3.1.1-54vqw                                     100m (10%)    1 (106%)    200Mi (7%)       500Mi (18%)    75m
  kube-system                 heapster-gke-d7c7cc669-xmltl                                 63m (6%)      63m (6%)    215440Ki (7%)    215440Ki (7%)  75m
  kube-system                 kube-dns-5c446b66bd-8s7h9                                    260m (27%)    0 (0%)      110Mi (4%)       170Mi (6%)     76m
  kube-system                 kube-dns-autoscaler-6b7f784798-hzwsj                         20m (2%)      0 (0%)      10Mi (0%)        0 (0%)         76m
  kube-system                 kube-proxy-gke-cluster-1-default-pool-d93b24f9-795t          100m (10%)    0 (0%)      0 (0%)           0 (0%)         76m
  kube-system                 l7-default-backend-84c9fcfbb-g4r2h                           10m (1%)      10m (1%)    20Mi (0%)        20Mi (0%)      76m
  kube-system                 metrics-server-v0.3.3-7599dd85cd-78kgg                       5m (0%)       100m (10%)  50Mi (1%)        300Mi (11%)    76m
  kube-system                 prometheus-to-sd-sx24z                                       1m (0%)       3m (0%)     20Mi (0%)        37Mi (1%)      76m
  kube-system                 stackdriver-metadata-agent-cluster-level-5db86f747c-2qm48    93m (9%)      93m (9%)    138640Ki (5%)    138640Ki (5%)  75m
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource                   Requests        Limits
  --------                   --------        ------
  cpu                        652m (69%)      1269m (135%)
  memory                     773920Ki (28%)  1405728Ki (52%)
  ephemeral-storage          0 (0%)          0 (0%)
  attachable-volumes-gce-pd  0               0
Events:                      <none>
```

### Monitoring node preemptions
If you are using preemptible nodes, you can follow GCE preemption actions through Operations > Logging > Logs Explorer. Type in following query to see preemptions in your cluster:
```
resource.type="gce_instance"
protoPayload.methodName="compute.instances.preempted"
```