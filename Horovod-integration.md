## Head pod configuration details

* Init container

| Volume mount| Mount path| Type|
|:------------- |:----- |:----- |
| host-discovery| /scratch/hostdiscovery| ConfigMap|

| Env variable| Value|
|:------------- |:----- |
|HD_FILE|/scratch/hostdiscovery/discover_hosts.sh|

* Pilot container

| Volume mount| Mount path| Type|
|:------------- |:----- |:----- |
| proxy-secret| /proxy | Secret |
| host-discovery| /scratch/hostdiscovery | ConfigMap|
| job-config| /scratch/jobconfig | ConfigMap|
| shared-dir| /scratch/shared | EmptyDir|
| ssh-keys| /scratch/ssh | Secret|

| Env variable| Value|
|:------------- |:----- |
|computingSite|CERN-EXTENSION_KUBERNETES_TEST|
|SHARED_DIR|/scratch/shared|
|CONFIG_DIR|/scratch/jobconfig|
|DIST_DIR|/scratch/dist/`<WORKER ID>`|
|HD_DIR|/scratch/hostdiscovery|
|SSH_DIR|/scratch/ssh|
|X509_USER_PROXY|/proxy/x509up_u25606_prod|
|HARVESTER_HOROVOD|True|
|RUCIO_ACCOUNT|pilot|
|WORK_DIR|/scratch/shared/pilot/|
|PAYLOAD_TANDEM_MODE|True|

* Evaluation container

| Volume mount| Mount path| Type|
|:------------- |:----- |:----- |
|  dist-dir| /scratch/dist| PersistentVolumeClaim|
|host-discovery| /scratch/hostdiscovery| ConfigMap|
|job-config| /scratch/jobconfig| ConfigMap|
|shared-dir| /scratch/shared |EmptyDir|
|ssh-keys| /scratch/ssh| Secret|

| Env variable| Value|
|:------------- |:----- |
|computingSite|CERN-EXTENSION_KUBERNETES_TEST|
|SHARED_DIR|/scratch/shared|
|CONFIG_DIR|/scratch/jobconfig|
|DIST_DIR|/scratch/dist/`<WORKER ID>`|
|HD_DIR|/scratch/hostdiscovery|
|SSH_DIR|/scratch/ssh|

## Worker pod configuration details

* horovod-workers container

| Volume mount| Mount path| Type|
|:------------- |:----- |:----- |
|dist-dir|/scratch/dist|PersistentVolumeClaim|
|ssh-keys|/scratch/ssh|Secret|

| Env variable| Value|
|:------------- |:----- |
|SSH_DIR|/scratch/ssh|
|DIST_DIR|/scratch/dist/`<WORKER ID>`|

