#### Multi-threading or multi-processing?
> Harvester has a multi-threading architecture. Each thread executes plugin's function synchronously. Plugins can spawn background processes and/or threads to process tasks asynchronously, but the number of background processes or threads must be controlled by plugins.

#### How grid plugin API work?     
> Each worker is identified by a unique identifier in the batch system like batch jobid and condor jobid. Plugins take actions with the identifier. 

#### Harvester handle heartbeats/status info back to panda?
> Harvester's propagator agents send heartbeats every 30 min for running jobs or immediately for finished/failed jobs. 

#### How Harvester uses external components like pilot, APF and aCT?
> It uses external components as libraries. i.e. in the same process and same memory space.

#### How are pilots killed?
> Normally pilots kill themselves once they get the kill command from PanDA through heartbeats. However, even if pilots stop sending heartbeats Harvester can get the list of stuck pilots from PanDA to directly kill them using condor_rm etc.