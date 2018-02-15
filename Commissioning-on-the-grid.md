This page describes commissioning efforts on the grid.

### Running a few thousands of workers on a single PQ
Done at CERN public resources with pull (Jan 2018). Several bug fixes but no performance issue was found. The number of running jobs at CERN-PROD-preprod was well hovered around 2k. 

---

### Testing unified pilot streaming (UPS) with a small number of workers
Done at CERN-PROD-DEV_UCORE (Feb 2018). A unified PQ was defined at CERN public resources. Multiple flavors of pilots were submitted to the PQ and they shared underlying CPU resources. The number of single core jobs was well limited. More details in [the presentation](https://docs.google.com/presentation/d/1S88jhZ0Gl5xHhBRr95HmHi2WRWpIzcTyL5fXn9lwiPs/edit?usp=sharing)

----

### Testing UPS at a large site
To be done at SWT2 or somewhere. The goals are to confirm UPS works properly and to see if harvester can automatically discover a proper queue limit. A new UCORE PQ will be created at the site where only harvester submits pilots while existing PQs will be set offline.  

----

### Running a harvester with hundreds of PQs
To be done. A harvester instance will be configured to submit pilots to hundreds of PQs where APF are submitting pilots. A small number of pilots for each PQ. Pilots from harvester and APF will go to the same PQs. Pilots from harvester can be distinguished with schedulerID=harvester-cern_cloud, so that the summary is available in [a pandamon page](https://bigpanda.cern.ch/jobs/?schedulerid=harvester-cern_cloud) The goals are to see if there is a performance issue in the harvester instance and to check if pilots are sent with proper attributes to each PQ.