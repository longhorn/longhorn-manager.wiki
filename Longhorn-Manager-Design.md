# Overview

The Longhorn Manager relays on Kubernetes to orchestrate Longhorn Engine instances to create a Longhorn volume. It is designed to scale to hundreds of thousands of hosts and millions of volumes.

The manager can scale because it is a global service(`DaemonSet`) that runs on every host in the cluster. Each instance of the Longhorn Manager runs an independent monitoring loop for all the volumes that attach to the same host.

The manager exposes the Longhorn API that can be called by the UI, or various formats of storage plugins, e.g. Kubernetes Flexvolume plugin. 

The manager is a stateless service by itself. All the states are stored in the Kubernetes as CRDs (`CustomResourceDefinition`). The core of the manager is multiple Kubernetes controllers, using to monitoring and acting based on the behavior of Longhorn Engine state, as well as various Kubernetes resources including the CRDs.

# Controllers
There are three major controllers maintaining the lifecycle of a Longhorn volume in the manager. They also correspond to the three CRDs the manager created: volume, engine, and replica.

## Replica Controller

The Replica Controller is responsible for bringing the replica pods to the desired state (`running` or `stopped`). Each replica resource corresponds to the pod with the same name.

If replica stopped during the normal running, the controller won't restart it. Instead, it will be put into Error state until the desired state changed to `stopped`.

### The Stateful Property of replica

Since replica is the place to store the actual data, it's stateful. The replica pod must be placed on the same node using the same path for the data. 

For the first time of starting a replica, the `NodeID` field of the replica is empty. In this case, we will schedule the replica according to the scheduling policy (e.g. try to avoid to have multiple replicas on the same node). After replica had been running for the first time, the `NodeID` would be written by the Replica Controller and it cannot be changed later - since it's corresponded to the data on the node now.

Since it's stateful, when a replica is being deleted, a cleanup job will be created to clean up the leftover on the node before the deletion is completed.

## Engine Controller

The Engine Controller is responsible for bringing the engine (previously called Longhorn controller) pods to the desired state (running or stopped), and monitoring the state reported by the engine for the Longhorn volume, as well as adjusting the replicas participated in the Longhorn Volume according to the spec.

The engine is stateless by itself.

Whenever an engine started running, a monitoring thread will be started on the same host by the controller. It will keep updating the state of replicas according to the engine's status report. In the engine resource spec, the controller will receive a list of replicas that SHOULD BE in the volume. The controller will constantly try to reconcile the two states to make sure it's consistent, e.g. it will remove the replicas SHOULDN'T BE in the volume, and add the replicas SHOULD BE in the volume (a.k.a. rebuilding).

The list of replicas is maintained by the Volume Controller.

## Volume Controller

The Volume Controller is working with the Engine and Replica controller to maintain a Longhorn volume's life cycle and keep it healthy whenever it's possible. See more detail in the Volume Operations.

# Volume Operations

The Volume Operational API calls can be issued to any manager in the Longhorn cluster. It will be automatically forwarded to the right manager if necessary.

## Create
1. Volume controller will create a new Engine resource and multiple Replica resources according to the requirement. All of which will be in stopped state (means the corresponding pod won't be created).
2. The volume will be in `detached` state.
    1. Volume cannot be used in the `detached` state. A volume must `attach` to a host before it can be used.

## Attach
1. Volume controller will find the known healthy replicas, set their desire state to `running`. Replica controllers will pick them up and start the replicas.
2. Volume controller will wait for all the Replicas to be `running`.
3. Volume controller will now set the Engine's `NodeID` to the node to be attached, and desire state to `running`. Engine controller will pick it up and start the engine pod on that node.
4. Volume controller will wait for the Engine to be `running`.
    1. The Engine controller's monitoring thread will be running and update the Engine resource to reflect the latest status of the replicas.
5. The volume is now `attached`.

## Detach
1. Volume controller will set the engine's desire state to `stopped`.
    1. Any manager can detach a volume. It's not necessary the manager on the same node that the volume attached to, in case the node or that manager goes down.
2. Wait for the engine resource to be `stopped`.
3. Set all the replicas' desire state to `stopped`.
4. Wait for all the replicas to be `stopped`.
5. The volume is now `detached`.

## Delete

The volume controller will delete the engine and replicas resources. Engine and replica controller will perform proper cleanup for themselves.

# Maintaining the health of the volume

The main work of the volume controller besides the normal volume operations is maintaining the health of the volume. That means at any given time, it will try to keep the number of healthy replicas connecting to the Longhorn engine to be the required number (normally 3 or more). Here is how it does it when the engine is `running`:
1. Clean up some of the replicas e.g.:
    1. which has been bad for a certain period of time (`StaleReplicaTimeout` in minutes)
    2. Which has been bad and haven't been healthy once.
        1. This happens when a rebuilding process was interrupted.
2. Get the latest status report from the engine resource, then
    1. Remove all the replicas in ERR state in the engine's replica list.
    2. Count how many healthy (RW) replicas connected to the engine.
3. Depends on how many healthy replicas connected to the engine
    1. If it's 0, then the volume is in the `Faulted` state. There is no way we can rescue it automatically. So volume will be detached.
    2. If the number is smaller than the required, the volume is in the `Degraded` state. Check if there are enough potentially healthy replicas (including new empty replicas and replicas during rebuilding). If not, create new empty replicas.
    3. If the number is equal to the required number, then the volume is in the `Healthy` state.
4. Start all the stopped potentially healthy replicas.
5. Update engine's replica list to reflect current running potentially healthy replicas.
	
