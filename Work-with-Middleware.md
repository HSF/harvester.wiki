## Introduction
It is possible to run core-part of harvester locally and peripheral-part remotely. This is typically useful to have a central harvester instance for multiple resources which have limited operational policies, e.g., HPCs where outbound network connections are forbidden, only ssh-access is allowed, and so on.
The following diagram shows normal sequence for an agent, a plugin, and a resource, 

<img src="https://github.com/PanDAWMS/panda-harvester/blob/master/images/Seq_wo_MW.png" width="500"> 

where the agent accesses the resource through the plugin. All of them run locally. Note that the resource in the picture essentially represents local API to the resource.    
<br/>
The sequence can be split using an RPC middleware as shown in the next picture,

<img src="https://github.com/PanDAWMS/panda-harvester/blob/master/images/Seq_with_MW.png" width="800"> 

where MW_Herder is a part of
the middleware running locally to manipulate MW_Bot. MW_Bot is also a part of the middleware running remotely to access the resource through the plugin. MW_Herder and MW_Bot communicate with each other though SSH tunnels. The MW_Herder behaves like the plugin from the agent point of view, while the plugin receives function calls from the MW_Bot. So the same agent and plugin can be used for both use-cases. Moreover, note that in the local/remote use-case, completely identical software stack is installed locally and remotely, so additional development is required for remote operation.

## Example at NERSC
This section describes how to configure harvester with the RPC middleware.

First you need to locally install harvester and configure cfg/json files as usual.
Then, if your queue has in panda_queueconfig.json something like
```python
                "prodSourceLabel": "managed",
                "submitter": {
                        "name": "DummySingletonSubmitter",
                        "module": "pandaharvester.harvestersubmitter.dummy_submitter"
                },
                "messenger": {
                        "name": "SharedFileMessenger",
                        "module": "pandaharvester.harvestermessenger.shared_file_messenger"
                },
```
you need to add an element with the `rpc` key and `"middleware": "rpc"` to agents which require remote access.

```python
                "prodSourceLabel": "managed",
                "rpc": {
                        "name": "RpcHerder",
                        "module": "pandaharvester.harvestermiddleware.rpc_herder",
                        "remoteHost": "cori04",
                        "remoteBindPort": 18861,
                        "numTunnels": 1,
                        "sshUserName": "your_username",
                        "sshPassword": "your_password",
                        "jumpHost": "cori.nersc.gov"
                },
                "submitter": {
                        "name": "DummySingletonSubmitter",
                        "module": "pandaharvester.harvestersubmitter.dummy_submitter",
                        "middleware": "rpc"
                },
                "messenger": {
                        "name": "SharedFileMessenger",
                        "module": "pandaharvester.harvestermessenger.shared_file_messenger",
                        "middleware": "rpc"
                },
```


```sh
$ module load python/2.7-anaconda-4.4
$ conda create -p ~/harvester python=2
```

```
$ python lib/python2.7/site-packages/pandaharvester/harvesterscripts/remote_install.py --queueName=PUSH_MODEL --remotePythonSetup "module load python/2.7-anaconda-4.4;source activate ~/harvester"
```

```
$ module load python/2.7-anaconda-4.4
$ source activate ~/harvester
$ python lib/python2.7/site-packages/pandaharvester/harvestermiddleware/rpc_bot.py
```