This check can be performed if at least one of the following pairs of dates exists

*  `tender.tenderPeriod.endDate`, `tender.contractPeriod.startDate`
*  `tender.tenderPeriod.endDate`, `date`
*  `tender.tenderPeriod.endDate`, `contracts[i].dateSigned`
*  `contracts[i].dateSigned`, `date`
*  `tender.tenderPeriod.endDate`, `awards[i].date`
*  `awards[i].date`, `date`
*  `awards[i].date`, `contracts[j].dateSigned`
    * only pairs where awards[i].id = contracts[j].awardID
*  `contracts[i].dateSigned`, `contracts[i].implementation.transactions[j].date`
    * only compare transactions that relates to the specific contract (those that are nested in a particular contract object)

Otherwise, the value is undefined

Result of this check consists of the application of [dates.coherent](./dates.coherent) rule on all above-mentioned pairs of dates