# Overview

Longhorn Manager replies on Kubernetes to orchestrate Longhorn volumes. It is designed to scale to hundreds of thousands of hosts and millions of volumes.

The manager can scale because it is a `DaemonSet` that runs on every host in the cluster. Each instance of the Longhorn Manager runs an independent monitoring loop for all the volumes that are attached to the same host.

The manager exposes the Longhorn API that can be called by the UI, or various formats of storage plugins, e.g. Kubernetes Flexvolume plugin. 

The manager is a stateless service by itself. All the states are stored in the Kubernetes as CRDs (`CustomResourceDefinition`). Longhorn Manager consists of multiple Kubernetes controllers. These Kubernetes controllers contain the logic required to manage elements of the Longhorn engine, including Longhorn replicas.

# Controllers
There are three major controllers maintaining the lifecycle of a Longhorn volume. They correspond to the three CRDs created by Longhorn manager: volume, engine, and replica.

## Replica Controller

The Replica Controller is responsible for bringing the replica pods to the desired state. Replica pods have two possible desired states: `running` or `stopped`. Each replica resource corresponds to the pod with the same name.

If replica stops by itself, the controller won't restart it. Instead, it will be put into `error` state until the desired state changed to `stopped`.

### The Stateful Property of replica

Since replica stores the actual data, it is stateful. The replica pod must be placed on the same node using the same path for the data. 

When a replica starts the first time, the `NodeID` field of the replica is empty. When the `NodeID` field is empty, we can schedule the replica according to capacity needs or anti-affinity policies. After replica had been running for the first time, the `NodeID` would be written by the Replica Controller and it cannot be changed any longer.

Since replica is stateful, a cleanup job will be created to clean up the leftover on the node when the replica is deleted.

## Engine Controller

The Engine Controller is responsible for 1) bringing the Longhorn engine (previously called Longhorn controller) pods to the desired state (running or stopped), 2) monitoring the state reported by the engine for the Longhorn volume, and 3) operating on the replicas participated in the Longhorn Volume according to the spec.

The engine pod is stateless.

Whenever an engine pod starts running, a monitoring thread will be started on the same host by the controller. It will keep updating the engine resource status (including, for example, status of its replicas) by querying the Longhorn engine (link to Longhorn engine commands). The engine resource spec consists of a list of replicas that should be in the volume. The engine controller, therefore, constantly attempts to reconcile In the engine status with engine resource spec. It initiates replica rebuild operations when necessary.

The list of replicas is maintained by the Volume Controller. (This does not make sense. Can we delete this?)

## Volume Controller

Volume Controller works with engine and replica controllers to manage a Longhorn volume's life cycle and maintain its health.

# Volume Operations

The Volume Operations API calls can be issued to any Longhorn manager instance in the Longhorn cluster. For certain operations, the API call will be forwarded to the Longhorn manager instance on the same host the volume is attached.

## Create
1. Volume controller creates a new Longhorn engine resource and replica resources. All resources will be in stopped state.
2. The volume will be in `detached` state.
    1. Volume cannot be used in the `detached` state. A volume must `attach` to a node before it can be used.

## Attach
1. Volume controller finds the known healthy replicas and sets their desire state to `running`. Replica controllers will notice the spec change and start the replicas.
2. Volume controller will wait for all the Replicas to be `running`.
3. Volume controller will now set Longhorn engine's `NodeID` to the node to be attached, and desire state to `running`. Engine controller will pick it up and start the engine pod on that node.
4. Volume controller will wait for the Engine to be `running`.
    1. The Engine controller's monitoring thread will be running and update the Longhorn engine resource to reflect the latest status of the replicas.
5. The volume is now `attached`.

## Detach
1. Volume controller sets Longhorn engine's desired state to `stopped`.
    1. Any manager can detach a volume. It's not necessary to forward the detach call to the manager instance on the same node that the volume attached to. Therefore even if the node a volume is attached goes down, another node can still detach the volume by force.
2. Volume controller waits for the engine resource to be `stopped`.
3. Volume controller sets all the replicas's desire state to `stopped`.
4. Volume controller waits for all the replicas to be `stopped`.
5. The volume is now `detached`.

## Delete

Volume controller deletes Longhorn engine and replicas resources. Engine and replica controllers will perform proper cleanup for themselves.

# Maintaining the health of the volume

The main work of the volume controller besides the normal volume operations is maintaining the health of the volumes. That means at any given time, it will try to keep the number of healthy replicas connecting to the Longhorn engine to be the required number (normally 2 or more). 

While the engine is `running`:
  1. Clean up the replicas:
    ⋅⋅1. which has been bad for a certain period of time (exceeds `StaleReplicaTimeout`)
    ⋅⋅2. Which has been bad and haven't been healthy once. (This happens when a rebuilding process was interrupted.)
  2. Get the latest status report from the engine resource, then
    ⋅⋅1. Remove all the replicas in ERR state in the engine's replica list.
    ⋅⋅2. Count how many healthy (RW) replicas connected to the engine.
  3. Check the number of healthy replicas connected to the engine
    ⋅⋅1. If it's 0, then the volume is in the `Faulted` state. There is no way we can rescue it automatically. So volume will be detached.
    ⋅⋅2. If the number is smaller than the required, the volume is in the `Degraded` state. Check if there are enough potentially healthy replicas (including new empty replicas and replicas during rebuilding). If not, create new empty replicas. The engine controller will then start the rebuild process.
    ⋅⋅3. If the number is equal to the required number, then the volume is in the `Healthy` state.
  4. Start all the stopped potentially healthy replicas.
  5. Update engine's replica list to reflect current running potentially healthy replicas.
	
