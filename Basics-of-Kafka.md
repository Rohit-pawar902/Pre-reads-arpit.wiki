###  Definition
Fault tolerant ,message-broker b/w language agnostic app ,order-maintain(for making consistency in messages),message persistent ,Parallelism at consumer level ,(Iterative consumption + pulled ) based approach,offset

Kafka is a message queuing system with a couple of twists. It offers low-latency message processing just like a great message queue, along with high availability and fault tolerance, but it brings additional possibilities that simple queuing can't offer.
Kafka is able to support publish-subscribe ("pub-sub") patterns while also being able to scale out across multiple servers and replay messages. As such, Kafka is a popular event streaming platform with replication, fanout, retention, and routing flexibility. These things matter when you're interested in reactive programming over imperative programming.

### Problem-statement:
low-latency-ingestion of amount of event data and 4scalable data pipeline 

the problem they originally set out to solve was low-latency ingestion of large amounts of event data from the LinkedIn website and infrastructure into a lambda architecture that harnessed Hadoop and real-time event processing systems. 

### Origin
* Apache Kafka why Kafka?
Jay Kreps: I thought that since Kafka was a 'system optimised for
writing'(Disk access pattern-append-only) using a writer’s name would make sense. I had taken a lot
of lit classes in colleague and liked Franz Kafka. Plus the name
sounded cool for an OS project

* LinkedIn switching from monolith(batch-process) to micro-services (because of higher adoption of user-crowd) 
* batch
* Now its time for making money from Data so need arises for reliable,faster,scaled data-pipeline ,ML, Business grow by insights .
* Go For messaging system?
Challenges: Sender not available , Sending too much(DoS):poll ,Receiver crash upon processing and for scale each one has to do separately,
* Queues **vs** Topics / supermarket **vs** television / wait until it's your turn **vs** Choose what you want to receive.
* Initially we used brokers(Rabbit-Queue)(have great delivery guarantees and support things such as transactions, protocol mediation, and message consumption tracking) and batch processing  
* Poll based approach Queue.(and some time a consumer got overwhelm). 
* So we came up with a real time fast stream solution called kafka.

### Intro And how Works
Architecture: producer,broker(topic,partition),consumer
Terms : 
* Topic(regular and compact ,& logical cover),
* Message(key-value),
* Partition(physical ,Key based groping ,Parallelism unit)
   * Order is guaranteed within the partition only.

### Features and Properties
* Fault-tolerant leader Election.
* Clustered-working no SPOF.
* Parallelism up-to (n)no of partition makes high throughput.
* Pulled (no DoS)consumer not gets overwhelm. 
* Kafka manages events that are suited for reactive programming.
* Kafka lets multiple consumers process different logic based on a single message(because its persistent) , like one consumer has to process order ,and one consumer using it for audit purpose.
* Disk-access pattern-append-only.

**Alternatives**

### Constraints and Limitations
* Kafka does not have individual message IDs. Messages are simply addressed by their offset in the log.
* Kafka also does not track the consumers that a topic has or who has consumed what messages. All of that is left up to the consumers.

### Optimisations
Because of those differences from traditional messaging brokers, Kafka can make optimisations.
* It lightens the load by not maintaining any indexes that record what messages it has. There is no random access — consumers just specify offsets and Kafka delivers the messages in order, starting with the offset.
* There are no deletes. Kafka keeps all parts of the log for the specified time.
* It can efficiently stream the messages to consumers using kernel-level IO and not buffering the messages in user space.
* It can leverage the operating system for file page caches and efficient writeback/writethrough to disk.

### Outcome
* auto-scaling-in less hurdle.
* Low latency data transfer
* parallelism at a certain level
* fault tolerant by distributing partition over cluster and making replicas of partition.

Kafka , Kafka-connect ,Kafka-Streams lib,
### References :
* https://www.linkedin.com/pulse/kafkas-origin-story-linkedin-tanvir-ahmed/ 
* https://events19.linuxfoundation.org/wp-content/uploads/2017/12/Apache-Kafka_Bernhard-H_oss_2018.pdf
* https://medium.com/analytics-vidhya/kafka-all-you-want-to-know-b9624e496006
* https://www.educba.com/kafka-version/
* https://kafka.apache.org/intro
* https://www.linkedin.com/pulse/how-kafka-so-efficient-tushar-goel/