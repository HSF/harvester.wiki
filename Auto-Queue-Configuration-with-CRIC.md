# Related Materials
#### Docs
https://docs.google.com/document/d/1E97LoQNWgukV0dUatCbIOxnZROJjMPV36LLwt6t0-90/edit?usp=sharing

#### Slides
https://docs.google.com/presentation/d/1dt2Fe2pkN-3F3xYJJ-HBVZyCCrvmKzOGFiXVky86VFc/edit?usp=sharing

# Introduction

See [docs](https://docs.google.com/document/d/1E97LoQNWgukV0dUatCbIOxnZROJjMPV36LLwt6t0-90/edit#heading=h.hd9dji3ysx14).

# Configuration on Harvester

Configuration on Harvester
To make harvester work with auto queue configuration, one needs some lines in harvester.cfg:
```
[qconf]

configFromCacher = True

queueList =
 DYNAMIC

resolverModule = pandaharvester.harvestermisc.info_utils

resolverClass = PandaQueuesDict


[cacher]

data =
 ...
 ddmendpoints_objectstores.json||(URL of remote object stores JSON)
 agis_ddmendpoints.json||(URL of remote DDM endpoint JSON)
 panda_queues.json||(URL of remote schedconfig JSON)
 queues_config_file||(URL of remote queue configuration JSON)
```

On CERN_central_A,B these URLs are:
* for AGIS **(obsoleted December 2020)**
```
data =
 ddmendpoints_objectstores.json||http://atlas-agis-api.cern.ch/request/ddmendpoint/query/list/?json&state=ACTIVE&site_state=ACTIVE&preset=dict&json_pretty=1&type[]=OS_LOGS&type[]=OS_ES
 panda_queues.json||http://atlas-agis-api.cern.ch/request/pandaqueue/query/list/?json&preset=schedconf.all&vo_name=atlas
 queues_config_file||https://raw.githubusercontent.com/PanDAWMS/harvester_configurations/master/GRID/common_grid_queueconfig_template.json
... # Don't delete other entries you might have in the cacher configuration
```
* links for CRIC **(recommended configuration)**. 
```
data = 
 ddmendpoints_objectstores.json||https://atlas-cric.cern.ch/api/atlas/ddmendpoint/query/?json&state=ACTIVE&site_state=ACTIVE&preset=dict&json_pretty=1&type[]=OS_LOGS&type[]=OS_ES
 panda_queues.json||https://atlas-cric.cern.ch/api/atlas/pandaqueue/query/?json
 agis_ddmendpoints.json||https://atlas-cric.cern.ch/api/atlas/ddmendpoint/query/list/?json&state=ACTIVE&site_state=ACTIVE&preset=dict&json_pretty=1
 queues_config_file||https://raw.githubusercontent.com/PanDAWMS/harvester_configurations/master/GRID/common_grid_queueconfig_template.json
... # Don't delete other entries you might have in the cacher configuration
```
Note that the CRIC links moved to https and require a certificate registered and authorised by CRIC. To authenticate in the https connection, Harvester will use the certificates configured here:
```
[pandacon]

...
# CA file: this path is the typical CA CERT coming in CSOps installed machines
ca_cert = /etc/pki/tls/certs/CERN-bundle.pem

# certificate
cert_file = <CERT FILE>

# key
key_file = <KEY FILE>
...
```
Because of the changes required for https, Harvester needs to have been updated after 3 July 2020. You can verify this in your pandaharvester/commit_timestamp.py file.

One can skip the line of “queues_config_file” if no remote queueconfig needed. 
There are other plugins that use "cacher" to download information for them, do not remove other entries.


# Details

## Basics

### Queue vs Template:

In Harvester queue configurations, an object (~JSON object) can be either a queue or a template.

#### Description
* Queue: A queue (or configuration of a queue) corresponds to the name of a real PanDA queue that Harvester works for. One can set a template of the queue in order to inherit all attributes (parameters) and values written in the template.
* Template: An abstract template of queue configuration meant to be reused in queues. Harvester does not store a template in DB and does not submit workers for a template.

#### Rules
* The object is a template if its name (key) ends up in "_TEMPLATE" or it has attribute `isTemplateQueue` set to be `True`. Otherwise, the object is a queue.
* A queue written in local or remote file takes a template with the attribute `templateQueueName` of the queue set to be the name of the template.
* A queue set on AGIS takes a template with name from PQ field `harvester_template`, or a default template name `<type>.<workflow>` (e.g. `production.push`) if field `harvester_template` is blank.
* Queue and template are exclusive to each others. A queue cannot be a template simultaneously and vice versa.
* A queue will be invalid if its `templateQueueName` is set to be an non-existing template or another queue. Harvester will ignore invalid queues.
* Nested templates is not allowed (and not possible) according to rules above.


### Attributes in Configurations
There are two types of attributes in harvester queue configurations:

#### Generic attributes
For general setup of the PQ. E.g. `maxWorkers`, `mapType`, etc.

#### Plugin attributes
For certain harvester plugin of the PQ. Contain subkey, subvalues. E.g. `monitor`, `submitter`, etc. and `common` (which applies to all plugins)


## Advanced

### Sources of queue configurations

Queue configurations can come from three kinds of sources:

* Local: Static JSON describing queue and/or template in a local file on harvester, say panda_queueconfig.json (filename defined in harvester.cfg)
* Remote: Static JSON describing queue and/or template in a remote file shared with HTTP URL (URL and related setup defined in harvester.cfg . See [how](https://github.com/HSF/harvester/wiki/Auto-Queue-Configuration-with-AGIS#configuration-on-harvester))
* Dynamic: Queues (only queues, no template) generated according to information on AGIS (related setup defined in harvester.cfg . See [how](https://github.com/HSF/harvester/wiki/Auto-Queue-Configuration-with-AGIS#configuration-on-harvester))

#### Acronyms
* **LT**: Local template, written in local queueconfig file (panda_queueconfig.json)
* **RT**: Remote template, on http source fetched by cacher (e.g. on GitHub)
* **FT**: Final template derived from RT and LT.
* **LQ**: Local queue configuration, written in local queueconfig file (panda_queueconfig.json)
* **RQ**: Remote queue configuration, on http source fetched by cacher, static (e.g. on GitHub)
* **DQ**: Dynamic queue configuration, configured with information from resolver (e.g. coming from AGIS)
* **FQ**: Final queue configuration of a PanDA queue derived from RQ, DQ, and LQ.

#### Priority rule
* Templates: LT > RT
* Queues: LQ > DQ > RQ

This priority rule for templates/queues with the same name from multiple sources will be taken in following steps.


### Dynamic Queues (DQ) set on AGIS
...to be continued...

### Update of a configuration
Here explains how a configuration A will be "updated" with another configuration B:
* For generic attributes in B but not in A: Add the attribute/value of B to A
* For generic attributes in both: Take the value of the same attribute in B
* For plugin attributes in B but not in A: Add the attribute and all keys/values of this attribute of B to A
* For plugin attributes in both: "Update" the attribute with B. That is, for all keys/values in the attribute of B, add the key/value to the attributes of A if the key does not exist in A's, or take the value of B's for the key if the key exists in A's.
* Some special attributes (say `isTemplateQueue`, `templateQueueName`) will be handled separately and not included during the update process (i.e. skipped).

### How does Harvester handle configurations from multiple sources

1. Collect configurations from all sources:
    * Get RTs and RQs from remote resource (e.g. GitHub, http URL)
    * Get LTs and LQs from local queueconfig file
    * Get DQs (only queue name, its template, and associate parameters) from AGIS

2. Generate final templates (FTs) via the rules:
    * If a RT (among RTs) and a LT (among LTs) have the same name, only the LT will be added to FTs. (following the priority rule)
    * Otherwise, all RTs and LTs without duplication in name will all be added to FTs.
    * That is, for any specific template name, FT = LT if LT exists else RT .

3. Define the template of each queue among all queues (RQ, DQ, LQ). Rules:
    * The template name for a queue will be defined by the queue with highest priority among all existing queue/queues among RQ, DQ, LQ with the same name AND taking a template. (following the priority rule)
    * If none of the queues with the same name takes template, then no template for this queue name.
    * That is, for any specific template name, its template name will be defined by: LQ if LQ exists and LQ takes template else (DQ if DQ exists and DQ takes template else RQ)
    
4. Generate configuration of each queue via steps:
    0. Start from an empty configuration object (say a JSON object `{}`)
    1. If the queue takes a template (decided in 3. above), then update (see [update](https://github.com/HSF/harvester/wiki/Auto-Queue-Configuration-with-AGIS#update-of-a-configuration)) the configuration object with the configurations of the template. If the queue takes an invalid template (not in FTs), then this queue will be skipped/unavailable in harvester. Otherwise, if no template taken, skip this step.
    2. If RQ exists, update the configuration object with RQ.
    3. If DQ exists, update the configuration object with DQ (only associate parameters count here).
    4. If LQ exists, update the configuration object with LQ.
    5. Then the configuration object is the FQ. In short, FQ = (template defined among RQ,DQ,LQ) updated with RQ, next updated with DQ, then updated with LQ .
    6. Go through some sanity checks, addition adjustments of FQ. If FQ ever gets checked as invalid (e.g. missing mandatory attributes like `submitter`), this queue will be skipped/unavailable in harvester.
    7. If FQ survives, it will be updated to harvester DB and harvester will submit workers for it.

## Examples
See [slides](https://github.com/HSF/harvester/wiki/Auto-Queue-Configuration-with-AGIS#slides) for some examples.


# FAQ
See [docs](https://github.com/HSF/harvester/wiki/Auto-Queue-Configuration-with-AGIS#docs).

...to be continued
