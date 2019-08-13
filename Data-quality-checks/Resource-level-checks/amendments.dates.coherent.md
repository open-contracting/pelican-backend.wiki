This check can be performed if at least one of the following pairs of dates exists

* `tender.tenderPeriod.startDate`, `tender.amendments[i].date`
* `tender.amendments[i].date`, `date`
* `awards[i].date`, `awards[i].amendments[j].date`
* `awards[i].amendments[j].date`, `date`
* `contracts[i].dateSigned`, `contracts[i].amendments[j].date`
* `contracts[i].amendments[j].date`, `date`

Otherwise, the value is undefined

Result of this check consists of the application of [dates.coherent](./dates.coherent) rule on all above-mentioned pairs of dates