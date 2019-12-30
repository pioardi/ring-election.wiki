# Ring-election under the hood

## Introduction 
Ring-election library is based on a p2p communication between nodes.

One node is the **leader** and will not have any assigned partitions, it will just handle the cluster.<br>
The other nodes are the **followers** and will have assigned partitions and send to the leader a periodic heartbeat.<br>
If the leader is died , another node will become the leader based on its **priority**.

## Terminology

* Leader , the node that will handle the cluster and will not have assigned partitions
* Follower , a node that will have assigned partitions and will work on them
* Heartbeat , a message sent periodically from the followers to leader node to keep track that is alive.
* Heartcheck , a process that run on the leader and go to check the last heartbeat received by each follower
* Priority , is assigned to each follower based on the time that they joined the cluster , when a node die the priority is decreased by one . If the leader die the node with lower priority will become the leader
* Node id , each follower node has an assigned id that is unique into the cluster

## Start up phase described
![StartUp](https://github.com/pioardi/ring-election/blob/master/doc/StartUp.png)

## Detect follower failures ( Heartbeat/Heartcheck )
![Detect Failures](https://github.com/pioardi/ring-election/blob/master/doc/DetectFailures.png)

# Leader Failure
![Leader Failure](https://github.com/pioardi/ring-election/blob/master/doc/LeaderFailure.png)


