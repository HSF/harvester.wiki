
# Kubernetes Plugin

## Handle CVMFS
A few possible ways:
* Install CVMFS on every Kubernetes node and mount.
* At CERN, use cvmfs-csi as a k8s pvc and sc to mount in container.

## Harvester server
### Installation procedures
After finished [Installation and Configuration](https://github.com/PanDAWMS/panda-harvester/wiki/Installation-and-configuration), please install kubernetes python client:
```
pip install kubernetes
```
### Setup and system configuration files
#### YAML file
Using the `Job` kind to prevent Pod from occupying resources after it completed.  
The following list shows parameters need to be modified:
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>metadata.name</td>
    <td>Job name</td>
  </tr>
  <tr>
    <td>spec.template.spec.containers.name</td>
    <td>Container name</td>
  </tr>
  <tr>
    <td>spec.template.spec.containers.image</td>
    <td>`atlasadc/atlas-grid-centos6` or `atlasadc/atlas-grid-slc6`</td>
  </tr>
</table>

The `command` content will be executed to setup container environment and then pull pilot to run.  
For example,
```
apiVersion: batch/v1
kind: Job
metadata:
  name: atlasadc-job
spec:
  template:
    spec:
      containers:
        - name: atlas-grid-centos6
          image: atlasadc/atlas-grid-centos6
          volumeMounts:
            - name: cvmfs
              mountPath: /cvmfs
          imagePullPolicy: IfNotPresent
          command:
            - "sh"
            - "-c"
            - >
              curl -4 https://bootstrap.pypa.io/2.6/get-pip.py -o /root/get-pip.py;
              if [ -s /root/get-pip.py ]; then
                 python /root/get-pip.py;
                 pip install requests subprocess32;
              fi;
              echo -e "export computingSite=$computingSite\nexport pandaQueueName=$pandaQueueName\nexport proxyContent='$proxyContent'\nexport workerID=$workerID\nexport logs_frontend_w=$logs_frontend_w\nexport logs_frontend_r=$logs_frontend_r\n" > /etc/profile.d/job-setup.sh;
              groupadd -g 1308 atlasprd;
              useradd -u 41000 -g 1308 atlasprd;
              su - atlasprd -c "cd /home/atlasprd; curl -4 https://raw.githubusercontent.com/mightqxc/panda-harvester/k8s/pandaharvester/harvestercloud/k8s_startup_script.py -o /home/atlasprd/k8s_startup_script.py; python /home/atlasprd/k8s_startup_script.py";
          securityContext:
            allowPrivilegeEscalation: false
      restartPolicy: Never
      volumes:
        - name: cvmfs
          hostPath:
            path: /cvmfs
          type: Directory
```
Set more than one container in YAML also works, but note that one worker is mapped to one container.  
The second container (or more) setup in YAML will be ignored.
  
If you run job on the Kubernetes cluster at CERN, please refer to CERN cloud document to setup CVMFS.  
See: http://clouddocs.web.cern.ch/clouddocs/containers/tutorials/cvmfs.html  
An example of setting CVMFS on nodes,   
```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-cvmfs-atlas
provisioner: csi-cvmfsplugin
parameters:
  repository: atlas.cern.ch
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-cvmfs-sft
provisioner: csi-cvmfsplugin
parameters:
  repository: sft.cern.ch
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-cvmfs-grid
provisioner: csi-cvmfsplugin
parameters:
  repository: grid.cern.ch
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: csi-cvmfs-atlas-pvc
spec:
  accessModes:
  - ReadOnlyMany
  resources:
    requests:
      storage: 1Gi
  storageClassName: csi-cvmfs-atlas
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: csi-cvmfs-sft-pvc
spec:
  accessModes:
  - ReadOnlyMany
  resources:
    requests:
      storage: 1Gi
  storageClassName: csi-cvmfs-sft
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: csi-cvmfs-grid-pvc
spec:
  accessModes:
  - ReadOnlyMany
  resources:
    requests:
      storage: 1Gi
  storageClassName: csi-cvmfs-grid
```
and job YAML,  
```
apiVersion: batch/v1
kind: Job
metadata:
  name: atlasadc-job
spec:
  template:
    spec:
      containers:
        - name: atlas-grid-centos6
          image: atlasadc/atlas-grid-centos6
          volumeMounts:
            - name: atlas
              mountPath: /cvmfs/atlas.cern.ch
            - name: sft
              mountPath: /cvmfs/sft.cern.ch
            - name: grid
              mountPath: /cvmfs/grid.cern.ch
          imagePullPolicy: IfNotPresent
          command:
            - "sh"
            - "-c"
            - >
              curl -4 https://bootstrap.pypa.io/2.6/get-pip.py -o /root/get-pip.py;
              if [ -s /root/get-pip.py ]; then
                 python /root/get-pip.py;
                 pip install requests subprocess32;
              fi;
              echo -e "export computingSite=$computingSite\nexport pandaQueueName=$pandaQueueName\nexport proxyContent='$proxyContent'\nexport workerID=$workerID\nexport logs_frontend_w=$logs_frontend_w\nexport logs_frontend_r=$logs_frontend_r\n" > /etc/profile.d/job-setup.sh;
              groupadd -g 1308 atlasprd;
              useradd -u 41000 -g 1308 atlasprd;
              su - atlasprd -c "cd /home/atlasprd; curl -4 https://raw.githubusercontent.com/mightqxc/panda-harvester/k8s/pandaharvester/harvestercloud/k8s_startup_script.py -o /home/atlasprd/k8s_startup_script.py; python /home/atlasprd/k8s_startup_script.py";
          securityContext:
            allowPrivilegeEscalation: false
      restartPolicy: Never
      volumes:
        - name: atlas
          persistentVolumeClaim:
            claimName: csi-cvmfs-atlas-pvc
            readOnly: true
        - name: sft
          persistentVolumeClaim:
            claimName: csi-cvmfs-sft-pvc
            readOnly: true
        - name: grid
          persistentVolumeClaim:
            claimName: csi-cvmfs-grid-pvc
            readOnly: true
  backoffLimit: 0
```
   
#### Queue Config
Before start Kubernetes plugin, the module and class name should be set in $PANDA_HOME/etc/panda/panda_queueconfig.json.  
Also some parameters need to be adjusted:
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>proxySecretPath</td>
    <td>Path of the proxy file inside container. Can work with the k8s secret managing proxy</td>
  </tr>
  <tr>
    <td>x509UserProxy</td>
    <td>Proxy file path on Harvester node to pass to container. Only works if proxySecretPath NOT set</td>
  </tr>  
  <tr>
    <td>cpuAdjustRatio</td>
    <td>Set ratio to adjust resource of CPU before pod creating (default is 100)</td>
  </tr>
  <tr>
    <td>memoryAdjustRatio</td>
    <td>Set ratio to adjust resource of memory before pod creating (default is 100)</td>
  </tr> 
  <tr>
    <td>k8s_yaml_file</td>
    <td>YAML file path which creates a kubernetes job</td>
  </tr>
  <tr>
    <td>k8s_config_file</td>
    <td>Configuration file path for Kubernetes client authentication</td>
  </tr>
  <tr>
    <td>k8s_namespace</td>
    <td>If you want to distinguish multiple teams or projects on cluster. See:https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/#when-to-use-multiple-namespaces</td>
  </tr>
</table> 

For example,
```
"ANALY_TAIWAN_TEST": {
…...
                "submitter": {
                        "name":"K8sSubmitter",
                        "module":"pandaharvester.harvestersubmitter.k8s_submitter",
                        "x509UserProxy": "/root/atlas-production.proxy"
                        "cpuAdjustRatio": 90,
                        "memoryAdjustRatio": 100
…...
                "monitor": {
                        "name":"K8sMonitor",
                        "module":"pandaharvester.harvestermonitor.k8s_monitor"
                },
                "sweeper": {
                        "name": "K8sSweeper",
                        "module": "pandaharvester.harvestersweeper.k8s_sweeper"
                },
                "common": {
                       "k8s_yaml_file": "/home/harvesteruser/atlas_job.yaml",
                       "k8s_config_file": "/home/harvesteruser/.kube/config",
                       "k8s_namespace": "default"
                }
        },
```



***
_Authored by Mandy Yang, FaHui Lin_