# Introduction

See "Related Doc" for now.
Documents will be moved here.


# Related Doc

https://docs.google.com/document/d/1E97LoQNWgukV0dUatCbIOxnZROJjMPV36LLwt6t0-90/edit?usp=sharing



# Details

## Basics

### Queue vs Template:

In Harvester queue configurations, an object (~JSON object) can be either a queue or a template.

#### Description
* Queue: A queue (or configuration of a queue) corresponds to the name of a real PanDA queue that Harvester works for. One can set a template of the queue in order to inherit all attributes (parameters) and values written in the template.
* Template: An abstract template of queue configuration meant to be reused in queues. Harvester does not store a template in DB and does not submit workers for a template.

#### Rules
* The object is a template if its name (key) ends up in "_TEMPLATE" or it has attribute `isTemplateQueue` set to be `True`. Otherwise, the object is a queue.
* A queue takes a template with the attribute `templateQueueName` of the queue set to be the name of the template.
* Queue and template are exclusive to each others. A queue cannot be a template simultaneously and vice versa.
* A queue will be invalid if its `templateQueueName` is set to be an non-existing template or another queue. Harvester will ignore invalid queues.
* Nested templates is not allowed (and not possible) according to rules above.


## Advanced

### Sources of queue configurations
#### Acronyms
* **LT**: Local template, written in local queueconfig file (panda_queueconfig.json)
* **RT**: Remote template, on http source fetched by cacher (e.g. on GitHub)
* **FT**: Final template derived from RT and LT.
* **LQ**: Local queue configuration, written in local queueconfig file (panda_queueconfig.json)
* **RQ**: Remote queue configuration, on http source fetched by cacher, static (e.g. on GitHub)
* **DQ**: Dynamic queue configuration, configured with information from resolver (e.g. coming from AGIS)
* **FQ**: Final queue configuration of a PanDA queue derived from RQ, DQ, and LQ.

### How does Harvester handle configurations from multiple sources

1. Collect configurations from all sources:
    * Get RTs and RQs from remote resource (e.g. GitHub, http URL)
    * Get LTs and LQs from local queueconfig file
    * From remote resource (e.g. GitHub, http URL) 
    Relations:
    FT = LT if existing else RT
    FQ = FT updated with RQ, then updated with DQ, then updated with LQ

...to be continued
