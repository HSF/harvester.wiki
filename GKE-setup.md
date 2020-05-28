* Create the GKE cluster on https://console.cloud.google.com/ or figure out how to do it through gcloud
* Install gcloud on the harvester host
* Get the kubeconfig file

Set where the kubeconfig file will be downloaded. If this variable points to an existing file, the configuration will be added!!!
```
export KUBECONFIG=/data/atlpan/k8_configs/CERN-EXTENSION_GKE_config
```
Get the configuration
```
gcloud container clusters get-credentials cluster-1
Fetching cluster endpoint and auth data.
kubeconfig entry generated for cluster-1.
```