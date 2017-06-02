Harvester supports various workflows with push/pull, heartbeat suppression, job late-binding, and one to many mapping between jobs and workers. This page explains how each workflow works. 

### 1-to-1 and pull
In this workflow, workers are submitted to scheduling systems without jobs. Each workers directly pulls a job directly from panda once the worker gets CPU.

### 1-to-1 and push

### 1-to-1 and push and job late-binding

### 1-to-1 and push and heartbeat suppression

### 1-to-many
This workflow is known as multi-workers. One job is shared by multiple workers.