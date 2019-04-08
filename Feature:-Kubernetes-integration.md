This page describe the feature https://github.com/rancher/longhorn/issues/461

# Workload identification for volume
Now users can identify workload for the existing volume by checking field `KubernetesStatus` of volume status.
e.g.:

```
$ kubectl -n longhorn-system get volume test1 -o yaml
apiVersion: longhorn.rancher.io/v1alpha1
kind: Volume
metadata:
  creationTimestamp: "2019-04-08T19:01:51Z"
  finalizers:
  - longhorn.rancher.io
  generation: 12
  labels:
    longhornvolume: test1
  name: test1
  namespace: longhorn-system
  resourceVersion: "1544377"
  selfLink: /apis/longhorn.rancher.io/v1alpha1/namespaces/longhorn-system/volumes/test1
  uid: c4aa3b60-5a30-11e9-be09-3200a374454e
spec:
  baseImage: ""
  engineImage: rancher/longhorn-engine:v0.4.1
  fromBackup: ""
  frontend: blockdev
  migrationNodeID: ""
  nodeID: ""
  numberOfReplicas: 3
  ownerID: test-rancher-cluster-0-node3
  pendingNodeID: ""
  recurringJobs: null
  size: "3221225472"
  staleReplicaTimeout: 20
status:
  conditions:
    scheduled:
      lastProbeTime: ""
      lastTransitionTime: "2019-04-08T19:01:52Z"
      message: ""
      reason: ""
      status: "True"
      type: scheduled
  currentImage: rancher/longhorn-engine:v0.4.1
  kubernetesStatus:
    LastPVCRefAt: ""
    LastPodRefAt: ""
    Namespace: longhorn-system
    PVCName: pvc-test1
    PVName: test1
    PVStatus: Bound
    PodName: ""
    PodStatus: ""
    WorkloadName: ""
    WorkloadType: ""
  robustness: unknown
  state: detached
```

## Definition of field `KubernetesStatus`

```
type KubernetesStatus struct {
    PVName   string
    PVStatus string

    Namespace    string
    PVCName      string
    LastPVCRefAt string

    PodName      string
    PodStatus    string
    WorkloadName string
    WorkloadType string
    LastPodRefAt string
}
```


### `PVName`, `PVStatus` 
Information of associated PV. These fields record live data only.

If these 2 fields are set, controller will reload/refresh associated PVC, Pod, and Workload status. If the corresponding field does not exist, the history data will be remained. Otherwise the controller will clear the history data.  
(If the bounded PVC exists, `LastPVCRefAt` will be cleared. `PVCName` and `PVCStatus` will be set. If the Pod exists, `LastPodRefAt` will be cleared. `PodName`, `PodStatus`, `WorkloadName`, and `WorkloadType` will be set).

If these 2 fields become empty, it means there is no associated PV for the volume. Then the fields for associated PVC, Pod, and Workload become history data (`LastPVCRefAt` and `LastPodRefAt` may be set).


### `PVCName`, `PVCStatus`
Information of associated PVC. These fields record live data or history data.

### `LastPVCRefAt` 
It is a Timestamp. And this field indicates whether `PVCName` and `PVCStatus` are live data or history data.
 
It will be set when **the `PVStatus` is transferred from `Bound` to other phase** or **PV is deleted**. And the corresponding PVC info becomes history data.

If it is empty, it means `PVCName` and `PVCStatus` are live data. 


### `PodName`, `PodStatus`
Information of associated Pod. These fields record live data or history data.

### `WorkloadName`, `WorkloadType`
Information of associated Workload. These fields record live data or history data.

These 2 fields are fetched from the pod. Hence the controller **won't check** the existence and status of the corresponding workload. 


### `LastPodRefAt`
It is a Timestamp. And this field indicates whether  `PodName`, `PodStatus`, `WorkloadName`, and `WorkloadType` are live data or history data.

It will be set when **the Pod is deleted** or **PV is deleted**. And the corresponding Pod and Workload info becomes history data.

If it is empty, it means `PodName`, `PodStatus`, `WorkloadName`, and `WorkloadType` are live data. 







