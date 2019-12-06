This check can be performed if at least one of the following pairs of dates exists

* `document.datePublished`, `document.dateModified`
* `document.datePublished`, `date`
* `document.dateModified`, `date`

`document` stands for all instances of
* `planning.documents[]` 
* `tender.documents[]`
* `awards[i].documents[]`
* `contracts[i].documents[]`
* `contracts[i].implementation.documents[]`
* ~~`contracts[i].milestones[j].documents[]`~~

Otherwise, the value is undefined

Result of this check consists of the application of [dates.coherent](./dates.coherent) rule on all above-mentioned pairs of dates