> :warning: Harvester Horovod integration is still work in progress

# Integration overview and concepts

Harvester has a set of plugins to create Horovod formations for distributed training in a Kubernetes cluster. A Horovod formation 
will include:
* A Head Pod with
   * A Pilot container that downloads the input data and interacts with iDDS to provide hyper parameter points and losses to obtained by the Evaluation container.
   * The Evaluation container provided by the user. This container executes the training script through Horovod, but does not participate in the computation itself.
   * Both containers will communicate through a `shared` directory mounted on both pods. This `shared` directory is local and not available to other pods. More details on the communication will be provided later on.
* A Kubernetes deployment with multiple Worker pods. Worker pods only run one container (the same as the Evaluation container). 
> :warning: currently the number of workers and their resources is hardcoded. This needs to be improved.

The Horovod formation communicates with each other over SSH. Harvester generates a set of SSH keys for each formation and distributes it to the formation. 

Head and Workers also require a `distributed` directory, which will be specific to each infrastructure provided. Current tests on Amazon use 
Elastic File System. In principle Google offers Filestore with equivalent options, although it has not been evaluated.
![Overview](https://github.com/HSF/harvester/blob/master/images/Horovod/1_overview.png)
![Formation](https://github.com/HSF/harvester/blob/master/images/Horovod/3_formation.png)
![Resources](https://github.com/HSF/harvester/blob/master/images/Horovod/2_resources.png)
![Weaknesses](https://github.com/HSF/harvester/blob/master/images/Horovod/4_issues.png)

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

