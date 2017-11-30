# This page is to collect some Condor knowledge and troubleshooting help

## Configuration
There are some example templates for the HTCondor plugin [here](https://github.com/PanDAWMS/panda-harvester/tree/master/examples). 
In order to properly point the configuration to your Condor resources, you need to:
* Look in [AGIS](http://atlas-agis.cern.ch/agis/pandaqueue/detail/AGLT2_LMEM-condor/full/) (replace the name of your PanDA queue in the URL) the name of the **condor-ce endpoint**.
* Lookup the **schedd** name:
```python
$ condor_q -p <ce-endpoint> -g | grep Schedd
-- Schedd: <schedd>...
```
* Change the grid_resource line in the sdf template to
```python 
grid_resource = condor <schedd> <ce-endpoint>
```
