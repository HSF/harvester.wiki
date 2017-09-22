## General notes
Most of plugin methods take instances of [JobSpec](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvestercore/job_spec.py) class or [WorkSpec](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvestercore/WorkSpec.py) class as input. The dictionary of job specifications given by the PanDA server is available in JobSpec.jobParams. Each worker communicates with Harvester through the access point which is specified in WorkSpec.getAccessPoint().
Some plugins need to access [FileSpec](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvestercore/file_spec.py) objects for their actions like staging in or out.

Plugins can be configured per panda queue in $PANDA_HOME/etc/panda/panda_queueconfig.json. Here is an example of [panda_queueconfig.json](https://github.com/PanDAWMS/panda-harvester/blob/master/examples/panda_queueconfig.json).
For example,

    "BNL_HARVESTER_TEST": {
        ...
	    "preparator":{
			"name":"DummyPreparator",
			"module":"pandaharvester.harvesterpreparator.dummy_preparator"

where _name_ and _module_ define the class name and the module name for the plugin, respectively. Internally “from [module] import [name]” is invoked. Each plugin should inherit from pandaharvester.harvestercore.plugin_base.PluginBase so that it can have arbitrary configuration parameters as long as their parameter names are not the same as _name_ or _module_.For example,

    "preparator":{
        "name":"XyzPreparator",
        "module":"pandaharvester.harvesterpreparator.xyz_preparator",
        "host":"abc.cern.ch",
        "port":123,
                               
Then “host” and “port” can be used in the plugin as instance variables, i.e. self.host and self.port.

Specifications of plugins and their methods are explained in the following sections.

## Stage-in
[Example](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvesterpreparator/dummy_preparator.py)

### Methods
**`def trigger_preparation(self, jobspec)`**

Trigger stage-in procedure synchronously or asynchronously for the job. Input file attributes are available through jobspec.get_input_file_attributes() which gives a dictionary. The key of the dictionary is LFN of the input file and the value is a dictionary of file attributes. The attribute names are fsize, guid, checksum, scope, dataset, and endpoint.

__Args:__

 name | type | description 
--- | --- | ---
jobspec | JobSpec | Job specifications

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False otherwise
error dialog | string | Error dialog if any
  
<br>

**`def resolve_input_paths(self, jobspec)`**

Set input file paths to jobspec.get_input_file_attributes[LFN]['path'] for the job. New input file attributes need to be set to jobspec using jobspec.set_input_file_paths() after setting the file paths.

__Args:__

 name | type | description 
--- | --- | ---
jobspec | JobSpec | Job specifications

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False otherwise
error dialog | string | Error dialog if any

<br>

**`def check_status(self, jobspec)`**

Check status of stage-in procedure. If that is done synchronously in trigger_preparation this method should always return True.

__Args:__

 name | type | description 
--- | --- | ---
jobspec | JobSpec | Job specifications

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False for failure, None if still on-going
error dialog | string | Error dialog if any

<br>

## Stage-out
[Example](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvesterstager/dummy_stager.py)

### Methods
**`def trigger_stage_out(self, jobspec)`**

Trigger stage-out procedure for the job.
Output files are available through jobspec.outFiles which gives a list of FileSpecs.
FileSpec.status should be checked to skip 'finished' or 'failed' files. If this method returns False,
stager invokes this method again after `triggerInterval` seconds which is defined in the stager section of panda_harvester.cfg. This means that if stage-out is permanently failed for a file, this method should
set fileSpec.status to 'failed' for the file and return True to give up further reattempts. fileSpec.attemptNr
is incremented every time the method is invoked, so that plugins can give up based on a large attemptNr. Note that fileSpec.status should be set to 'finished' only when the file is actually transferred to the destination but not when transfer requests are successfully received by 3rd party service. For the latter case, fileSpec.status should be untouched, so that the file will be checked in the check_status method as described in the next section.   

__Args:__

 name | type | description 
--- | --- | ---
jobspec | JobSpec | Job specifications

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False otherwise
error dialog | string | Error dialog if any

<br>

**`def check_status(self, jobspec)`**

Check status of stage-out procedure. If that is done synchronously in trigger_stage_out this method should always return True. Output files are available through jobspec.outFiles which gives a list of FileSpecs. FileSpec.status needs to be set to 'finished' if stage-out was successful for a file, or to 'failed' if it failed. If this method returns False, stager invokes this method again after `checkInterval` seconds.

__Args:__

 name | type | description 
--- | --- | ---
jobspec | JobSpec | Job specifications

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False otherwise
error dialog | string | Error dialog if any

<br>

**`def zip_output(self, jobspec)`**

Zip output files. This method loops over jobspec.outFiles to make a zip file for each outFileSpec from FileSpec.associatedFiles which is a list of toZipFileSpec to be zipped. The file path is available in toZipFileSpec. One zip files are made, their toZipFileSpec.path and toZipFileSpec.fsize need to be set.

__Args:__

 name | type | description 
--- | --- | ---
jobspec | JobSpec | Job specifications

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False otherwise
error dialog | string | Error dialog if any

<br>

## Monitor

[Example](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvestermonitor/dummy_monitor.py)

**`def check_workers(self, workspec_list)`**

Check status of workers. This method takes a list of WorkSpecs as input argument
and returns a list of worker's statuses. Nth element in the return list corresponds to the status of Nth WorkSpec in the given list. Worker's status is one of WorkSpec.ST_finished, WorkSpec.ST_failed, WorkSpec.ST_cancelled, WorkSpec.ST_running, WorkSpec.ST_submitted.

__Args:__

 name | type | description 
--- | --- | ---
workspec_list | [WorkSpec,] | A list of Work specifications instances

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False otherwise
status list | [string,] | a list of worker's statuses

<br>

## Submitter

[Example](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvestersubmitter/dummy_submitter.py)

**`def submit_workers(self, workspec_list)`**

Submit workers to a scheduling system like batch systems and computing elements. This method takes a list of WorkSpecs as input argument, and returns a list of tuples. Each tuple is composed of a return code and a dialog message. Nth tuple in the returned list corresponds to submission status and dialog message for Nth worker in the given WorkSpec list. A unique identifier is set to WorkSpec.batchID when submission is successful, so that they can be identified in the scheduling system. It would be useful to set other attributes like queueName (batch queue name), computingElement (CE's host name), and nodeID (identifier of the node where the worker is running).

__Args:__

 name | type | description 
--- | --- | ---
workspec_list | [WorkSpec,] | A list of Work specifications instances

__Return:__

name | type | description 
--- | --- | ---
status and dialog message list | [(bool, string),] | A list of tuples. Each tuple is composed of submission status (True for success, False otherwise) and dialog message

<br>

## Sweeper

[Example](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvestersweeper/dummy_sweeper.py)

**`def kill_worker(self, workspec)`**

Kill a worker in a scheduling system like batch systems and computing elements. This method takes a WorkSpec as input argument, and returns a tuple of a return code and a dialog message.

__Args:__

 name | type | description 
--- | --- | ---
workspec | WorkSpec | Work specifications

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False otherwise
error dialog | string | Error dialog if any

<br>

**`def sweep_worker(self, workspec)`**

Perform cleanup procedures for a worker, such as deletion of work directory. This method takes a WorkSpec as input argument, and returns a tuple of a return code and a dialog message.

__Args:__

 name | type | description 
--- | --- | ---
workspec | WorkSpec | Work specifications

__Return:__

name | type | description 
--- | --- | ---
return code | bool | True for success, False otherwise
error dialog | string | Error dialog if any

<br>

