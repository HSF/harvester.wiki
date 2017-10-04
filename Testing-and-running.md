## Tests

First setup environment variables.
```sh
$ source etc/sysconfig/panda_harvester
```
All log files are available in the logdir which is defined in etc/panda/panda_common.cfg.
The filename is panda-*ClassName*.log where *ClassName* is a plug-in or agent class name.

### Unit tests
* Testing the local database and connection to PanDA
```sh
$ python lib/python*/site-packages/pandaharvester/harvestertest/basicTest.py
```

* Testing submission and monitoring with the batch system
```sh
$ python lib/python*/site-packages/pandaharvester/harvestertest/submitterTest.py [PandaQueueName]
```

* Testing stage-in
```
python lib/python*/site-packages/pandaharvester/harvestertest/stageInTest.py [PandaQueueName]
```

* Testing stage-out
```sh
python lib/python*/site-packages/pandaharvester/harvestertest/stageOutTest.py [PandaQueueName]
```

### Functional tests
Harvester runs multiple threads in parallesl so that debugging is rather complicated. However, functions can be
gradually executed by using
```sh
$ python lib/python*/site-packages/pandaharvester/harvesterbody/master.py --pid $PWD/tmp.pid --single
```

----------

## Run
Start daemon
```sh
$ python lib/python*/site-packages/pandaharvester/harvesterbody/master.py --pid $PWD/tmp.pid
```
Stop deamon

```sh
$ kill -USR2 `cat $PWD/tmp.pid`
```
If you have [init.d script](https://github.com/PanDAWMS/panda-harvester/wiki/Installation-and-configuration#initd-script)
```
$ etc/rc.d/init.d/panda_harvester start
$ etc/rc.d/init.d/panda_harvester stop
```
