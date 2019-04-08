This page describe the feature https://github.com/rancher/longhorn/issues/461

# Workload identification for volume
Now users can identify current workload or workload history for the existing volume by checking field `kubernetesStatus` in the response of api `/v1/volumes/{name}` (method `GET`).
e.g.:

```
{
  "created": "2019-04-08 19:01:51 +0000 UTC",
  "currentImage": "rancher/longhorn-engine:v0.4.1",
  "engineImage": "rancher/longhorn-engine:v0.4.1",
  "fromBackup": "",
  "frontend": "blockdev",
  "id": "test1",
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
  "links": {
    "self": "…/v1/volumes/test1",
  },
}
```


## History information
The history helps users identify the last workload using the volume. Then users can recover or retrieve the history data for the workload.

`LastPodRefAt` and `LastPVCRefAt` indicate whether the fields are recording history information.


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
Information of associated PV.

If these 2 fields are set, the history information will be cleanup. Then the associated PVC, Pod, and Workload will be reloaded and set if possible.

If these 2 fields become empty, it means there is no associated PV. Then the fields for PVC, Pod, and Workload become history data (`LastPVCRefAt` and `LastPodRefAt` will be set) if possible.


### `PVCName`, `Namespace`, `LastPVCRefAt`

Information of associated PVC. 

When `PVCName`, `Namespace`, and `LastPVCRefAt` are set, these fields record the history information. 

When `PVCName`, `Namespace` are set and `LastPVCRefAt` is empty, these fields record the current PVC information. 

`LastPVCRefAt` is a Timestamp that records when the PVC information becomes history. 
It will be set when **the `PVStatus` is transferred from `Bound` to other phase** or **the PV is deleted**. 


### `PodName`, `PodStatus`, `WorkloadName`, `WorkloadType`, `LastPodRefAt`

`PodName` and `PodStatus` records information of associated Pod.

`WorkloadName` and `WorkloadType` record information of associated Workload. These fields are synchronized with the pod information. 

When `PodName`, `PodStatus`, and `LastPodRefAt` are set, these fields record the history information. 

When `PodName`, `PodStatus` are set and `LastPodRefAt` is empty, these fields record the current Pod information. 

`LastPodRefAt` is a Timestamp that records when the pod information becomes history. 
It will be set when **the Pod is deleted** or **the PV is deleted**.
