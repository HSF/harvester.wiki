## Plug-in descriptions

### Proxy Cache CredManager
This credential manager periodically retrieves a VOMS proxy from the panda server which caches proxies using the proxy cache mechanism. A no-VOMS proxy is used to access the panda server while a VOMS proxy is used for storage access etc.

![](https://github.com/PanDAWMS/panda-harvester/blob/master/images/Plugin_ProxyCacheCredMgr.png)

The following procedures are required.

1. Upload a proxy to myproxy.
```sh
$ myproxy-init -s myproxy.cern.ch -x -Z '/DC=ch/DC=cern/OU=Organic Units/OU=Users/CN=pandasv1/CN=531497/CN=Robot: ATLAS Panda Server1' -d -k panda -c 4383 -t 0
```
2. Run the following command to get the DN and an extracted name from the proxy 
```sh
$ python lib/python*/site-packages/pandaharvester/harvestertest/cleanDN.py [proxy_file]
```
3. Submit a [JIRA](https://its.cern.ch/jira/projects/ATLASPANDA) ticket to register the DN and extracted name.

Then
1. The DN is registered in the ATLAS_PANDAMETA.users table. The "p" bit needs to be set in the gridpref field.
1. The extracted name is added to ATLAS_PANDAMETA.cloudconfig.pilotowners if DN-based access (i.e. access with no-VOMS proxy) is required for all sites or ATLAS_PANDAMETA.schedconfig.DN for some sites if DN-based access is required for only those sites.

Once those procedures are done, following parameters need to be set in panda_harvester.cfg.
```python
[credmanager]
# module name
moduleName = pandaharvester.harvestercredmanager.proxy_cache_cred_manager
# class name
className = ProxyCacheCredManager
# cert file
certFile = <filename for VOMS proxy>
# voms
voms = atlas:/atlas/Role=production
```
Note that certFile in the pandacon section is the filename for no-VOMS proxy. Harvester uses the no-VOMS proxy
to retrive a VOMS proxy from the panda server.

----

### Shared File Messenger
This messenger propagates messages between Harvester and worker using files in a directory (access point) on shared file system. Filenames are defined in the **payload_interaction** section in harvester_config.cfg.
In the following, `blah` stands for a filename defined in **harvester_config.payload_interaction.blah**.

#### Get jobs
The worker (payload) needs to put a file with `jobRequestFile` to get jobs. This file can be empty since Harvester only checks if the file exists. Currently the number of jobs per worker is statically defined in the cfg file. This will be improved to dynamically change the number of jobs, and thus `jobRequestFile` will a json dump of some job request parameters such as nJobs, nCores, wallTime, etc. Once Harvester finds `jobRequestFile`, it makes a file with `jobSpecFile` which is a json dump of a dictionary {pandaID_1:jobSpec.jobParams, pandaID_2: ...}, in order to feed jobs to the worker. A pool file catalog `xmlPoolCatalogFile` is created at the same time. If you want to see an example of jobSpec.jobParams [this page](https://github.com/PanDAWMS/panda-harvester/wiki/Developer-Q&A#how-to-play-with-jobspec-or-workspec-objects) will help. Then Harvester deletes `jobRequestFile`. 

#### Update jobs
The worker can update job attributes like coreCount, startTime, endTime, maxPSS, etc, by putting a file `workerAttributesFile`. The file is a json dump of {attribute:value}. Attribute names are defined as arguments of the updateJob method for [JobDispatcher](https://github.com/PanDAWMS/panda-server/blob/master/pandaserver/jobdispatcher/JobDispatcher.py) in the PanDA server. If `jobReportFile` is put the contents is reported as jobReport.json to PanDA.

#### Get events
The worker needs to put a file with `eventRequestFile` to get events. The file is a json dump of a dictionary {'nRanges':???, 'pandaID':???, 'taskID':???, 'jobsetID':???}. Harvester makes a file with `eventRangesFile` which is a json dump of a list [{'eventRangeID': ???, 'LFN': ???, 'lastEvent': ???, 'startEvent': ???, 'scope':???, 'GUID':???},], and then deletes `eventRequestFile`.

#### Update events
The worker needs to put a file with `updateEventsFile` after checking the file doesn't exist. The file is a json dump of a dictionary {eventRangeID_1:status, eventRangeID_2:status, ...}. Once Harvester finds the file, it is renamed to `updateEventsFile`.read to avoid overwriting. `updateEventsFile`.read is deleted after Harvester updates the database.

#### Stage-out
If output files are produced for some events or jobs the worker needs to put a file with `eventStatusDumpJsonFile`. Especially `eventStatusDumpJsonFile` and `updateEventsFile` need to be put at the same time if the files are produced for some events. The file is a json dump of a dictionary {pandaID_1:[{'eventRangeID':???, 'path':???, 'type':???, ('chksum'???)}, ...], pandaID_2:[...], ...}, where 'type' is 'output', 'es_output', or 'log'. Harvester uploads files depending on the 'type'. 'chksum' is calculated using adler32 if omitted. The file is deleted once Harvester updates the database.   

