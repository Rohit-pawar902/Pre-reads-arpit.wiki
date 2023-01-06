**Leader Election**
A leader election algorithm describes how a cluster of nodes without a leader can communicate with each other to choose exactly one of themselves to become the leader. The algorithm is executed whenever the cluster starts or when the leader node goes down. 

Sometimes horizontally scaling a system is as simple as spinning up a cluster of nodes and letting each node respond to whatever subset of the incoming requests they receive. At other times, the task at hand requires more precise coordination between the nodes and it’s helpful to have a leader node directing what the follower nodes work on.

**Problem Statement**
We have master-slave architecture for co-coordinating and managing work assignments b/w nodes . but there is no selection of efficient master according to runtime scenario , also it has problem of spof and the major one is manual intervention needed on failure. 

then we came up the idea of dynamic leader and Leader Election, In which we just not pick leader but make an efficient choice for leader.  

**Origin : **

* Distributed-system
* Master-slave
* Leader-strategy
* How it works Leader thing and other one node detect leader is down we need to elect election
* Heart-beat,elect election 
* sync/async strategy : intro + Problem 
    async -> can't guarantee both safety(one leader elect only) and liveness (ensuring that every node completes election)   
    sync -> maintain safety and liveness but practically its not possible(can't be able to synchronise cluster) ,not possible for scale.


**Features and properties : **

* Deal with only 1 Node for status of all node.
* Provides Fault-tolerant behaviour
* consistency more because it has track and control
* Detection of leader is done by heart-beat mechanism.
 
Types of Leader Algorithms
* Bully : sync , numeric id , id comparison higher the id you will be the leader 
* Paxos : async ,Proposal making for leader ,more the acceptance of proposal of leader you will be the winner.
* Raft : async ,paxos upgrade , non-blocking strategy
* Apache Zookeeper : async ,works on ZAB(zookeeper atomic broadcast) , changes broadcast to all and leader election on id based by default. 

&

Properties/signs to use Leader Election/Use-case : 
1. every node has roughly the same nature.
2. coordination among node needs.
3. strong consistency in distributed system needs.(because all nodes must be at the same phase like different bank-servers).

* When each node is roughly the same and there is no clear contender for a permanently assigned leader:
* When the cluster is performing a complex task that requires close collaboration:
* When the system executes many distributed writes to data and requires good consistency:

**Alternatives** 

Alternatives to leader election are based on the premise that coordination is possible without a dedicated leader node, thus achieving the primary function of leader election with lower implementation complexity.

* Locking - (optimistic locking) A locking model ensures that concurrent operations on a shared resource don't conflict by only allowing changes from one node at a time (Sync in among all nodes ,means all nodes have updated information).

* Idempotent APIs - consistent interactions with shared resources (example : user payment initiates and network lose but transaction happens , and when user comes again it will initiate process again but there must be idempotent-api-process followed that if one transaction on(detect it) not go for another one).

* Workflow Engines - nodes co-ordination by using an centralised decision making system. 

**Variety of use cases**

* Solr-cloud
* AWS RDBMS leader Election 
* Implement Leader Election with Kubernetes ([Read the answer](https://kubernetes.io/blog/2016/01/simple-leader-election-with-kubernetes/))
* Design a Distributed Message Queue ([Read the answer](https://serhatgiydiren.github.io/system-design-interview-distributed-message-queue))
* Implement Leader Election in Google Cloud ([Read the answer](https://cloud.google.com/blog/topics/developers-practitioners/implementing-leader-election-google-cloud-storage))

**Versions and Improvements**

**Constraints and Limitations**

* Partial deployment of node is hard in leader elected system.
* Leader starts making bad decisions.
* a bad implementation can end up with “split brain” where two leaders try to control at the same time, or no leader is elected and the cluster can’t coordinate.
* single leader is the single point of scaling. 
* Hard to maintain consistent nature and implement.

**Outcome**
* Fault tolerant
* scalable 




Refrences
* https://igotanoffer.com/blogs/tech/leader-election-system-design-interview#:~:text=A%20leader%20election%20algorithm%20describes,the%20leader%20node%20goes%20down.
* https://www.enjoyalgorithms.com/blog/leader-election-system-design
* https://stackoverflow.com/questions/4706959/leader-election-algorithm#:~:text=In%20Master%2Dslave%2C%20the%20normal,the%20machines%20will%20become%20master.