This page describes the feature https://github.com/rancher/longhorn/issues/461

# Workload identification for volume
Now users can identify current workload or workload history for existing Longhorn volumes by checking field `kubernetesStatus` in the response of API `/v1/volumes/{name}` (method `GET`).
e.g.:

```
{
  "created": "2019-04-08 19:01:51 +0000 UTC",
  "currentImage": "rancher/longhorn-engine:v0.4.1",
  "engineImage": "rancher/longhorn-engine:v0.4.1",
  "fromBackup": "",
  "frontend": "blockdev",
  "id": "test1",
  ...
  "kubernetesStatus": {
    "lastPVCRefAt": "",
    "lastPodRefAt": "",
    "namespace": "default",
    "pvName": "test1",
    "pvStatus": "Bound",
    "pvcName": "www-web-0",
    "workloadsStatus": [
    {
      "podName": "web-0",
      "podStatus": "Running",
      "workloadName": "web",
      "workloadType": "StatefulSet",
    },
    {
      "podName": "web-0-extra",
      "podStatus": "Running",
      "workloadName": "",
      "workloadType": "",
    },
    ],
  },
  ...
  "links": {
    "self": "…/v1/volumes/test1",
  },
}
```


## About historical status

There are a few fields in the `kubernetesStatus` can contain the historical status instead of the current status. Those fields can be used to help users figuring out which workload has used the volume in the past.

There are two special fields, `lastPodRefAt` and `lastPVCRefAt`, indicate whether the correlated fields contains historical status or current status. When set, it indicates the correlated fields contain historical status and were last updated at the time indicated. When empty, it indicates the correlated fields contain the current status.

## Definition of field `KubernetesStatus`

```
    type KubernetesStatus struct {
	PVName   string `json:"pvName"`
	PVStatus string `json:"pvStatus"`

	Namespace    string `json:"namespace"`
	PVCName      string `json:"pvcName"`
	LastPVCRefAt string `json:"lastPVCRefAt"`

	WorkloadsStatus []WorkloadStatus `json:"workloadsStatus"`
	LastPodRefAt    string           `json:"lastPodRefAt"`
    }

    type WorkloadStatus struct {
	PodName      string `json:"podName"`
	PodStatus    string `json:"podStatus"`
	WorkloadName string `json:"workloadName"`
	WorkloadType string `json:"workloadType"`
    }
```


### `PVName`, `PVStatus` 
Information on associated PV.

If these two fields are set or modified, they indicate the current associated PV's name and status. And all historical data will be cleared.

If these two fields are cleared, they indicate there is no associated PV for this volume and all other fields become history. Then `LastPVCRefAt` and `LastPodRefAt` will be set if correlated fields are not empty.

### `PVCName`, `Namespace`, `LastPVCRefAt`

Information on associated PVC. 

When `LastPVCRefAt` is empty, it indicates there is a PVC bound with the PV currently, and both `PVCName` and `Namespace` contain the information of the PVC.

When `LastPVCRefAt` is set, it indicates there is no PVC bound with the PV currently, and both `PVCName` and `Namespace` contain the information of the last associated PVC.

`LastPVCRefAt` contains a timestamp that records when the PVC information becomes history. It will be set when **the `PVStatus` transitioned from `Bound` to another phase or the PV was deleted**. 
Noticing that the PVC information becoming history means the associated workload information may also become history. Hence `LastPodRefAt` will be set if `WorkloadsStatus` is not empty.


### `WorkloadsStatus`, `LastPodRefAt`, `PodName`, `PodStatus`, `WorkloadName`, `WorkloadType`

Information on all associated Pods and Workloads. It's possible that multiple pods can use the same PVC hence `WorkloadsStatus` is a list here.

For each `WorkloadStatus`, `WorkloadName` and `WorkloadType` are always in sync with `PodName` and `PodStatus`.

When `LastPodRefAt` is empty, it indicates that there are Pods (and potentially Workloads) currently using this volume, and the fields contain the information of the Pods and Workloads.

When `LastPodRefAt` is set, it indicates that there are no Pod or Workload currently using this volume, and the field `WorkloadsStatus` contains the information of last Pods/Workloads used the volume.

`LastPodRefAt` is a timestamp that records when the pod information becomes history. It will be set for one of following situations: 
  1. **when no live pod is using this volume**
  2. **when PVC is no longer bounded with PV**
  3. **when the PV was deleted**
