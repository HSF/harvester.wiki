## File grouping for file transfers

JobSpec and DBInterface provide a couple of functions which allow plugins to easily group input or output files and to keep track of status for each group. [This plugin](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvesterpreparator/dummy_preparator.py) shows how JobSpec functions are used, and [another plugin](https://github.com/PanDAWMS/panda-harvester/blob/master/pandaharvester/harvesterstager/dummy_bulk_stager.py) shows how DBInterface functions are used.

### JobSpec Methods

**`def get_input_file_attributes(self, skip_ready=False)`**

This method returns a dictionary of input file attributes. The key of the dictionary is the logical file name (LFN) of the input file and the value is a dictionary of file attributes (fsize, guid, checksum, scope, dataset, attemptNr and endpoint). attemptNr show how many times the file was tried for the action such as checking and preparing. If skip_ready is set to True, files are ignored if they are already in ready state. Concerning file status see the next section.  

**`def get_output_file_specs(self, skip_done=False)`**

This method returns a list of output FileSpecs. If skip_done is set to True, files are ignored if they are already finished or failed. FileSpec.attemptNr shows how many times the file was tried for the action such as checking and staging out.

**`def set_groups_to_files(self, id_map)`**

To set group information to files. id_map is a dictionary of {identifier_string: {'lfns': [LFN, ...], 'groupStatus': status_string}. Identifier_string is the identifier of the file group, which contains files with the lfns, and can be an arbitrary string. Status_string can also be an arbitrary string, but groups are ignored for the file->group lookup once the status_string is set to 'failed'. 

**`def update_group_status_in_files(self, identifier_string, status_string)`**

This method updates status of the group. Status_string is explained in the set_groups_to_files method. 

**`def get_groups_of_input_files(self, skip_ready=False)`**

To get a dictionary of {identifier_string: a dictionary of the group information} for input files. If skip_ready is set to True, the method returns groups of the input files which are not in ready state, which could be useful in the check_status method of preparator plugins. Keys of the group information dictionary are groupStatus and groupUpdateTime which are updated when the `set_groups_to_files` or `update_group_status_in_files` method is called.

**`def get_groups_of_output_files(self)`**

This methods works for output files as get_groups_of_input_files(). It doesn't take an extra argument since finished or failed files are automatically removed.

<br>

### DBInterface Methods

Note that plugins can access the DB through the self.dbInterface member which is automatically installed by plugin_factory when plugins are instantiated.  

**`def get_files_with_group_id(self, identifier_string)`**

This method returns the list of FileSpecs which have the same group identifier and may belong to different jobs.

**`def set_file_group(self, file_specs, identifier_string, status_string)`**

This method sets group information (identifier and status) to files.

**`def get_object_lock(self, object_name, lock_interval)`**

This method locks an object for lock_interval sec. This could be useful for plugins to take an action exclusively in multi-threading environment.

**`def release_object_lock(self, object_name)`**

This method releases the lock for an object, so that another thread can take the exclusive action next. 

<br>

## Protection against double input file transfers
If multiple jobs are fetched and they use the same input files, preparatory triggers stage-in only for the first job while keeping the others on hold until input files are successfully transferred. First, file status is set to `to_prepare` for the first job and `preparing` doe the other jobs. Once the check_status method of preparator plugin returns True for a job, file status is changed to `ready`. If the file status changes from `preparing` it inherits the grouping information, which is explained in the above section, of the first job.


<br>

## Logging
The following parameters are available to optimize logging in etc/panda/panda_common.cfg. 

Name | Description  
--- | --- 
log_level | Logging level. See [python doc](https://docs.python.org/2/library/logging.html#logging-levels). Can be CRITICAL, ERROR, WARNING, INFO, DEBUG (default), or NOTSET.
rotating_policy | Policy for log rotation. Can be time, size, or none. time : rotation at certain timed intervals, size : rotation at a predetermined size, none : no rotation (default).
rotating_backup_count | How many old log files should be saved. Effective unless rotating_policy=none. 1 by default.
rotating_max_size | Rotation happens when the file size (in MB) is about to be exceeded. Effective only when rotating_policy=size. 1024 by default.
rotating_interval | Rotation interval in hours. Effective only when rotating_policy=time. 24 by default.

<br>

## Profiling
Harvester support statistic, deterministic, or thread-aware profiling. Statistic profiling is done with python's standard profilers, while deterministic or thread-aware profiling is done with the [pprofile](https://pypi.python.org/pypi/pprofile) package which needs to be installed using pip:
```sh
$ pip install pprofile
```
Harvester is launched with a profiler if the `--profiler_output` option is given to master.py. The option specifies the filename where the results of the profiler are dumped. If profiling is in the deterministic or thread-aware mode and the filename starts with "cachegrind.out", the results are written in the callgrind profile format which allows the file to be browsed with [kcachegrind](https://kcachegrind.github.io/html/Home.html). If profiling is in the statistic mode, the dumo file can be analyzed using python's standard pstats package. Profiling is in the statistic mode by default, and can be changed with the `--profile_mode` option, "d" for the deterministic mode and "t" for the thread-aware mode. You can find detailed explanations about profiling modes in the [pprofile's page](https://pypi.python.org/pypi/pprofile). Note that the dump file is produced only when harvester is properly terminated with the USR2 or TERM signal, i.e.,
```sh
$ kill -USR2 `cat $PWD/tmp.pid`
```
or 
```sh
$ kill `cat $PWD/tmp.pid`  
```

## How to publish batch logs
Batch logs can be published through pandamon. Two modes to expose batch log files.

![](https://github.com/PanDAWMS/panda-harvester/blob/master/images/BatchLog.png)

### Via local httpd
The batch system and/or scheduler puts log files in a directory where a local httpd is running.
The URLs of log files need to be set by each submitter plugin to the WorkSpec using the `set_log_file`
which is explained below.
Pandamon exposes logs to users through the local httpd
Local http or root privilege is required to run httpd and/or open firewall conduit.

### Via special panda server
There is a Panda server with a large disk where analysis users upload input sandbox, aka pandacache.
Harvester can periodically upload batch log files. The full paths of log files need to be set to the
WorkSpec by each submitter plugin. 
Pandamon exposes the log files to users through the panda server.
This is typically good for resources like HPCs where harvester is running with user account without httpd or firewall conduit. 

**`def WorkSpec.set_log_file(self, log_type, path_or_url)`**

This method is used to set a URL or path of a log file to the WorkSpec. `log_type` can be `batch_log`, `stdout`, or `stderr`.
If `path_or_url` starts with 'http' or 'https', it is regarded as a URL. Otherwise, it is regarded as a file path.
 
   