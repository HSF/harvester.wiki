![Overview](https://github.com/HSF/harvester/blob/master/images/Horovod/1_overview.png)
![Resources](https://github.com/HSF/harvester/blob/master/images/Horovod/2_resources.png)
![Formation](https://github.com/HSF/harvester/blob/master/images/Horovod/3_formation.png)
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

