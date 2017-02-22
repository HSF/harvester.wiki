# Plugin API specifications

## General notes
Most of plugin methods take instances of [JobSpec](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvestercore/job_spec.py) class or [WorkSpec](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvestercore/WorkSpec.py) class as input. The dictionary of job specifications given by the PanDA server is available in JobSpec.jobParams. Each worker communicates with Harvester through the access point which is specified in WorkSpec.getAccessPoint().

Specifications of plugins and their methods are explained as follows.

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
status code | bool | True for success, False otherwise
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
status code | bool | True for success, False otherwise
error dialog | string | Error dialog if any
