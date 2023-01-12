**Definition**:fault tolerant ,message-broker b/w language agnostic app ,order-maintain(for making consistency in messages),message persistent ,Parallelism at consumer level ,iterative based approach,offset

**Problem-statement**:
low-latency-ingestion of amount of event data and 4scalable data pipeline 

the problem they originally set out to solve was low-latency ingestion of large amounts of event data from the LinkedIn website and infrastructure into a lambda architecture that harnessed Hadoop and real-time event processing systems. 

**Origin**
Apache Kafka
* LinkedIn switching from monolith to micro-services (because of higher adoption of user-crowd) 
* Now its time for making money from Data so need arises for reliable,faster,scaled data-pipeline.
*We have already   Queues 
* Initially we used brokers(RabbitQueue)(have great delivery guarantees and support things such as transactions, protocol mediation, and message consumption tracking) and batch processing 

* Enterprise jms but it takes much time (and some time a consumer got overwhelm) 
* so we came up with a real time fast stream solution.

**Intro how**
Architecture: producer,broker(topic,partition),consumer
Terms : 
* Topic(regular and compact ,& logical cover),
* Message(key-value),
* Partition(physical ,Key based groping ,Parallelism unit)

**Features and Properties**
* fault-tolerant leader Election
* clustered-working no SPOF
* Parallelism upto no of partition  

**Alternatives**

**Constraints and Limitations**
* Kafka does not have individual message IDs. Messages are simply addressed by their offset in the log.
* Kafka also does not track the consumers that a topic has or who has consumed what messages. All of that is left up to the consumers.

**Optimizations:**
Because of those differences from traditional messaging brokers, Kafka can make optimizations.

* It lightens the load by not maintaining any indexes that record what messages it has. There is no random access — consumers just specify offsets and Kafka delivers the messages in order, starting with the offset.
* There are no deletes. Kafka keeps all parts of the log for the specified time.
* It can efficiently stream the messages to consumers using kernel-level IO and not buffering the messages in user space.
* It can leverage the operating system for file page caches and efficient writeback/writethrough to disk.

**Outcome**
* auto-scaling-in less hurdle.
* Low latency data transfer
* parallelism at a certain level
* fault tolerant by distributing partition over cluster and making replicas of partition.

Kafka , Kafka-connect ,Kafka-Streams lib,
References :
https://www.linkedin.com/pulse/kafkas-origin-story-linkedin-tanvir-ahmed/ 
