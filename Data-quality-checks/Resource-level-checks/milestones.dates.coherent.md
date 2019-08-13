This check can be performed if at least one of the following pairs of dates exists

* `milestone.dateModified`, `date`
* `milestone.dateMet`, `date`

`milestone` states for all instances of
* `planning.milestones[]` 
* `tender.milestones[]`
* `contracts[i].milestones[]`
* `contracts[i].implementation.milestones[]`

Otherwise, the value is undefined

Result of this check consists of the application of [dates.coherent](./dates.coherent) rule on all above-mentioned pairs of dates