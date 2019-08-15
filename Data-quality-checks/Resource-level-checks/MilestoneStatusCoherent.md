This check is calculated by application of [milestone.status.consistent](./milestone.status.consistent) rule on all instances of `$ref: "#/definitions/Milestone"` from

* planning.milestones[]
* tender.milestones[]
* contracts[i].milestones[]
* contracts[i].implementation.milestones[]