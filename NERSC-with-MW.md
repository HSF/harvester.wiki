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