1. Setup the standard Harvester server following [the general instructions](https://github.com/PanDAWMS/panda-harvester/wiki/Installation-and-configuration) in this Wiki
2. Install and configure the [NGINX side service](https://github.com/PanDAWMS/panda-harvester/wiki/Production-server-info#nginx). The ports specified in the ngingx.conf template, **need to be accessible from GCE**.
3. Be sure the GCE block in [the harvester configuration](https://github.com/PanDAWMS/panda-harvester/blob/master/templates/panda_harvester.cfg.rpmnew.template) is correct and all the files specified are in place.

```sh
[googlecloud]

# zone where you are booting up your VMs and storage, e.g. us-east1-b
zone = us-east1-b
# project defined in the google compute account, where the activity will be billed
project = atlas-harvester
# private service account json generated in the google cloud management console
service_account_file = /path/to/service_file.json
# file with the user data to send to CERN VM
user_data_file = /path/to/user_data.txt
# image to use
image = https://www.googleapis.com/compute/v1/projects/atlas-harvester/global/images/cernvm4-micro-3-0-6
# harvester frontend
harvester_frontend = aipanda170.cern.ch:25443
```