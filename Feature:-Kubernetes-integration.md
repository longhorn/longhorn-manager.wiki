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
    "namespace": "longhorn-system",
    "pvcName": "pvc-test1",
    "pvName": "test1",
    "pvStatus": "Bound",
    "podName": "",
    "podStatus": "",
    "workloadName": "",
    "workloadType": "",
  },
  ..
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

	PodName      string `json:"podName"`
	PodStatus    string `json:"podStatus"`
	WorkloadName string `json:"workloadName"`
	WorkloadType string `json:"workloadType"`
	LastPodRefAt string `json:"lastPodRefAt"`
    }
```


### `PVName`, `PVStatus` 
Information on associated PV.

If these two fields are set, they indicate the current associated PV's name and status.

### `PVCName`, `Namespace`, `LastPVCRefAt`

Information on associated PVC. 

When `LastPVCRefAt` is empty, it indicates there is a PVC bound with the PV currently, and both `PVCName` and `Namespace` contain the information of the PVC.

When `LastPVCRefAt` is set, it indicates there is no PVC bound with the PV currently, and both `PVCName` and `Namespace` contain the information of the last associated PVC.

`LastPVCRefAt` contains a timestamp that records when the PVC information becomes history. It will be set when **the `PVStatus` transitioned from `Bound` to another phase or the PV was deleted**. 


### `PodName`, `PodStatus`, `WorkloadName`, `WorkloadType`, `LastPodRefAt`

Information on associated Pod and Workload.

`WorkloadName` and `WorkloadType` are always in sync with `PodName` and `PodStatus`.

When `LastPodRefAt` is empty, it indicates that there are Pod (and potentially Workload) currently using this volume, and the fields contain the information of the Pod and Workload.

When `LastPodRefAt` is set, it indicates that there are no Pod or Workload currently using this volume, and the fields contain the information of last Pod/Workload used the volume.

`LastPodRefAt` is a timestamp that records when the pod information becomes history. It will be set when **the Pod was deleted or the PV was deleted**.
