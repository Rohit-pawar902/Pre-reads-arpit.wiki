**Leader Election**
A leader election algorithm describes how a cluster of nodes without a leader can communicate with each other to choose exactly one of themselves to become the leader. The algorithm is executed whenever the cluster starts or when the leader node goes down. 

Sometimes horizontally scaling a system is as simple as spinning up a cluster of nodes and letting each node respond to whatever subset of the incoming requests they receive. At other times, the task at hand requires more precise coordination between the nodes and it’s helpful to have a leader node directing what the follower nodes work on.

**Problem Statement**


**Features and properties**

**Types of Leader Algorithms**
* Bully
* Paxos
* Raft
* Apache Zookeeper

&

Properties/signs to use Leader Election : 
1. every node has roughly the same nature.
2. coordination among node needs.
3. strong consistency in distributed system needs.(because all nodes must be at the same phase like different bank-servers).

* When each node is roughly the same and there is no clear contender for a permanently assigned leader:
* When the cluster is performing a complex task that requires close collaboration:
* When the system executes many distributed writes to data and requires good consistency:


**Alternatives **

Alternatives to leader election are based on the premise that coordination is possible without a dedicated leader node, thus achieving the primary function of leader election with lower implementation complexity.

* Locking - (optimistic locking) A locking model ensures that concurrent operations on a shared resource don't conflict by only allowing changes from one node at a time (Sync in among all nodes ,means all nodes have updated information).

* Idempotent APIs - consistent interactions with shared resources.

* Workflow Engines - nodes co-ordination by using an centralised decision making system. 



**Variety of use cases**
* Implement Leader Election with Kubernetes ([Read the answer](https://kubernetes.io/blog/2016/01/simple-leader-election-with-kubernetes/))
* Design a Distributed Message Queue ([Read the answer](https://serhatgiydiren.github.io/system-design-interview-distributed-message-queue))
* Implement Leader Election in Google Cloud ([Read the answer](https://cloud.google.com/blog/topics/developers-practitioners/implementing-leader-election-google-cloud-storage))

**Versions and Improvements**

**Constraints and Limitations**

* single point of failure
* The leader / follower model generally makes the best practices of partial
* leader starts making bad decisions
* a bad implementation can end up with “split brain” where two leaders try to control at the same time, or no leader is elected and the cluster can’t coordinate. As such, leader election should only be used when there is a need for complex coordination or strong consistency, and none of the alternatives fit the situation.

**Outcome**


Refrences
https://igotanoffer.com/blogs/tech/leader-election-system-design-interview#:~:text=A%20leader%20election%20algorithm%20describes,the%20leader%20node%20goes%20down.