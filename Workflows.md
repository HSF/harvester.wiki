Harvester supports various workflows with push/pull, heartbeat suppression, job late-binding, and one to many mapping between jobs and workers. It is possible to configure workflow per queue. This page explains how each workflow works. 

### 1-to-1 and pull
Workers are submitted to scheduling systems without jobs. Each worker pulls a job directly from panda once the worker gets compute resources. Workers directly send heartbeats to panda.

### 1-to-1 and push
Jobs are prefetched and bound to workers before being submitted to scheduling systems. Each worker has one job. Harvester sends heartbeats for jobs on behalf of workers.  

### 1-to-1 and push and heartbeat suppression
Jobs are prefetched and bound to workers before being submitted to scheduling systems. After that workers send heartbeats by themselves.

### 1-to-1 and push and job late-binding
Jobs are prefetched while workers are submitted to scheduling systems asynchronously. Harvester gives one job to each worker once it gets compute resources. Typically this workflow is used for HPCs with long waiting batch queues and jumbo jobs.

### 1-to-many and push
This workflow is aka multi-worker workflow. Each job is prefetched to be bound to multiple workers. Harvester collects and combine information from all workers to send heartbeats for the job.
Typically this workflow is used for HPCs with backfill mode and jumbo jobs.

### 1-to-many and push and job late-binding
This workflow is similar to the above, but the job is given to workers once they get compute resources.
Typically this workflow is used for spiky opportunistic resources with jumbo jobs.

### Many-to-1 and push (Not yet implemented)
This workflow is aka multi-job workflow. Multiple jobs are prefetched to be bound to one worker. Harvester converts worker's information to job attributes and send them as heartbeats.