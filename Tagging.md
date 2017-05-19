Although the HEAD version of the master brach is always regarded to be deployable, the master branch is tagged to make deployment and operation easier.
The master branch is tagged just before adding changes which break backward compatibilities, such as adding new tables and/or columns to the DB, changing or adding new attributes to the config file.  Note that bug fixes or adding new plugins wouldn't make new tags since generally they keep backward compatibilities. The versioning string is composed of 'v' and 3 digits like v1.2.3.
Tags will help to find commits which can be safely merged or rebased. For example, if 
```sh
$ git log master --oneline --decorate | head -20
7b1fde2 (origin/master, origin/HEAD, master) added apache_messenger
ddd52c5 Merge branch 'master' of https://github.com/PanDAWMS/panda-harvester
c5374ac (tag: v0.0.2) Merge pull request #11 from PanDAWMS/OLCF_validation
abc179a Fixed according to comments.
29b0580 SAGA submitter for simple payload. Fixes in dummy_sumitter and simple_worker_maker.
a44267c (HEAD, origin/My_Branch, My_Branch) fixed for pull
321e5bd added Sweeper.sweep_worker
ba65ad7 Merge remote-tracking branch 'origin/master'
926f398 added Sweeper
34283f6 (tag: v0.0.1) Merge pull request #10 from dougbenjamin/master
8f1313d protection against existing symlinks
a329811 add Shared File Messenger pic
b8108ba fixed http header
...
```
the **My_Branch** branch would safely be able to merge commits until c5374ac. In other words some changes
would be needed in the DB or the config file to merge changes after the v0.0.2 tag.
  