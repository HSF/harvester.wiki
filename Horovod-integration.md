> :warning: Harvester Horovod integration is still work in progress

# Integration overview and concepts

Harvester has a set of plugins to create Horovod Formations (own nomenclature) for distributed training in a Kubernetes cluster. A Horovod Formation  will include:
* A Head Pod with
   * A Pilot container that downloads the input data and interacts with iDDS to provide hyper parameter points and losses to obtained by the Evaluation container.
   * The Evaluation container provided by the user. This container executes the training script through Horovod, but does not participate in the computation itself.
   * Both containers will communicate through a `shared` directory mounted on both pods. This `shared` directory is local and not available to other pods. More details on the communication will be provided later on.
* A Kubernetes Deployment with multiple Worker pods. Worker pods only run one container (the same as the Evaluation container). 
> :warning: currently the number of workers and their resources is hardcoded. This needs to be improved.

The Horovod Formation communicates with each other over SSH. Harvester generates a set of SSH keys for each Formation and distributes it to the Formation. 

Head and Workers also require a `distributed` directory, which will be specific to each infrastructure provider. Current tests on Amazon use 
Elastic File System. In principle Google offers Filestore with equivalent options, although it has not been evaluated. If the infrastructure provider does not offer distributed filesystems that can be mounted to the pods, this model can not be used.

![Overview](https://github.com/HSF/harvester/blob/master/images/Horovod/1_overview.png)

Head and Worker pods require different resources. 
* The Head is lightweight, since it is only responsible for data management and communication with services. However if the Head pod is lost, the work of the whole Formation is lost. Therefore it makes sense to run the Head on a modest, on-demand VM with CPU only.
* The Workers run the heavy training and ideally require GPU resources. We need to evaluate if it is possible to run Workers on Spot/Pre-emptible nodes and how resilient (Elastic) Horovod is to losing nodes.
> :warning: GPU not tried out at the point of this writing.

With this in mind, the Kubernetes cluster is created with two separate node groups (or node pools). Each node group is created with a node label, that is also added to the Pod metadata so that the Pods are mapped to the appropriate node.

Ideally the node groups will be autoscaled.
 
![Formation](https://github.com/HSF/harvester/blob/master/images/Horovod/3_formation.png)

Since a Horovod Formation is actually comprised of two independent Kubernetes entities (Head Pod + Worker Deployment), Harvester needs to watch both entities independently. Production experience will help to enhance the mapping to internal states.

![Weaknesses](https://github.com/HSF/harvester/blob/master/images/Horovod/4_issues.png)

# Interactions

The following figure gives a high level overview (it's more complicated than that) of the interactions between containers.
* The pilot stages in the input and runs the pre-process. The pre-process generates the input.json file with the hyper parameter points to be used in the training. The pilot will create a `in_sync` file in the `shared` directory to indicate the evaluation container to start running. 
* The Evaluation script will trigger and copy the `input.json` to the `distributed` directory. Then it will execute the `horovodrun` script, which starts the training in the Worker pods.
* The Worker pods need to generate the `output.json` containing the loss in the `distributed `directory. 
* The Evaluation script will propagate it to the `shared` directory for the pilot and write a `out_sync` synchronization file. It will also copy all files in the `distributed` directory (e.g. checkpoint files) to the `shared` directory under a `output_n` sub-folder.
> :warning: Currently everything in the shared directory will get pushed out as part of the `logfiles` dataset, instead of the `output` dataset. This procedure will need to be refined and potentially also select which files are needed by the job submitter.
* This procedure is repeated until there are no more hyper parameter points to process.
* The pilot then stages out and exits.
* Finally, when Harvester detects that the pilot has exited, it will shutdown the Formation.

![Communications](https://github.com/HSF/harvester/blob/master/images/Horovod/5%20-%20communications.png)

# Pod configuration details

## Head pod configuration details

### Init container

| Volume mount| Mount path| Type|Description|
|:------------- |:----- |:----- |:----- |
| host-discovery| /scratch/hostdiscovery| ConfigMap| Init container checks this directory until the host discovery file with worker IPs has been populated by Harvester|


| Env variable| Value|
|:------------- |:----- |
|HD_FILE|/scratch/hostdiscovery/discover_hosts.sh|

### Pilot container

| Volume mount| Mount path| Type|Description|
|:------------- |:----- |:----- |:----- |
| proxy-secret| /proxy | Secret | Grid proxy |
| ssh-keys| /scratch/ssh | Secret| SSH keys generated to communicate within the Horovod formation|
| host-discovery| /scratch/hostdiscovery | ConfigMap| Contains file with worker IP addresses|
| job-config| /scratch/jobconfig | ConfigMap| PanDA ID and PFC files |
| shared-dir| /scratch/shared | EmptyDir| Shared directory in Head Pod for Evaluation and Pilot container communication|

| Env variable| Value|
|:------------- |:----- |
|computingSite|CERN-EXTENSION_KUBERNETES_TEST|
|CONFIG_DIR|/scratch/jobconfig|
|HD_DIR|/scratch/hostdiscovery|
|WORK_DIR|/scratch/shared/pilot/|
|SHARED_DIR|/scratch/shared|
|DIST_DIR|/scratch/dist/`<WORKER ID>`|
|SSH_DIR|/scratch/ssh|
|X509_USER_PROXY|/proxy/x509up_u25606_prod|
|HARVESTER_HOROVOD|True|
|RUCIO_ACCOUNT|pilot|
|PAYLOAD_TANDEM_MODE|True|

### Evaluation container

| Volume mount| Mount path| Type|Description|
|:------------- |:----- |:----- |:----- |
| dist-dir| /scratch/dist| PersistentVolumeClaim| Distributed directory across Horovod formation |
|host-discovery| /scratch/hostdiscovery| ConfigMap|Contains file with worker IP addresses|
|job-config| /scratch/jobconfig| ConfigMap| PanDA ID and PFC files. Not required by Evaluation container|
|shared-dir| /scratch/shared |EmptyDir| Shared directory in Head Pod for Evaluation and Pilot container communication|
|ssh-keys| /scratch/ssh| Secret| SSH keys generated to communicate within the Horovod formation|

| Env variable| Value|
|:------------- |:----- |
|computingSite|CERN-EXTENSION_KUBERNETES_TEST|
|SHARED_DIR|/scratch/shared|
|CONFIG_DIR|/scratch/jobconfig|
|DIST_DIR|/scratch/dist/`<WORKER ID>`|
|HD_DIR|/scratch/hostdiscovery|
|SSH_DIR|/scratch/ssh|

## Worker pod configuration details

### horovod-workers container

| Volume mount | Mount path | Type | Description |
|:------------- |:----- |:----- |:----- |
| dist-dir | /scratch/dist | PersistentVolumeClaim | Distributed directory across Horovod formation |
| ssh-keys | /scratch/ssh | Secret | SSH keys generated to communicate within the Horovod formation |

| Env variable| Value|
|:------------- |:----- |
|SSH_DIR|/scratch/ssh| 
|DIST_DIR|/scratch/dist/`<WORKER ID>`| 

# Directory structure

* `$DIST_DIR`: input.json, output.json and any other intermediate file. Accessible by Evaluation and Worker containers.
* `$SHARED_DIR`
   * PanDA_Pilot2_`<PID>`_`<TIME>` (Dir A)
      * /PanDA_Pilot2-`<PanDA ID>`/ (Dir B)
         * logs: `pilotlog.txt`, `payload.stdout`, `payload.stderr`
         * source code, input...
         * `workDir` (Dir C)

   * payload_workdir: symlink to `workDir` (Dir C)
      * `input.json`, `output.json` and any other HPO related files

# TLDR
> :warning: PREPARE INDICATIONS FOR JOB SUBMITTER ON WHERE TO READ INPUT FILES AND WRITE OUTPUT FILES!
* images
* exec file
* `exec_in_container.sh` file:

```
-bash-4.2$ cat exec_in_container.sh
#!/bin/bash

echo "Start training"
horovodrun -np 2 --host-discovery-script $HD_DIR/discover_hosts.sh python /<FULL_PATH>/train_mnist_horovod.py --fraction 0.01 --epochs 3 --log-dir $SHARED_DIR/payload_workdir/distributed
echo "Finish training"
```
> 🛑 : Always use full paths!