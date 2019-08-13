This check can be performed if at least one of the following pairs of dates exists

* `period.startDate`, `period.endDate`

`period` stands for all instances of

* `tender.tenderPeriod`
* `tender.enquiryPeriod`
* `tender.awardPeriod`
* `tender.contractPeriod`
* `award.contractPeriod`
* `contract.period`

Otherwise, the value is undefined

Result of this check consists of the application of [dates.coherent](./dates.coherent) rule on all above-mentioned pairs of dates