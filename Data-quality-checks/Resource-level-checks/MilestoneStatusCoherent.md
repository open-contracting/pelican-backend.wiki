This check is calculated by application of [milestone.status.coherent](./milestone.status.coherent) rule on all instances of `$ref: "#/definitions/Milestone"` from

* planning.milestones[]
* tender.milestones[]
* contracts[i].milestones[]
* contracts[i].implementation.milestones[]