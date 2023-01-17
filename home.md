# Checks

## Resource level

### Methodology
*  Each check consists of 1..N applications of a particular rule
*  Specific rule can be applied multiple times if the resource contains several fields of the same type or if some field contains array of multiple instances.
*  The check passes if all applications of a particular rule pass
*  The check fails if any application of the rule fails
*  There exists a separate status for resources where no application of the rule can be performed
*  All rule application results must be stored identifying data that were tested
*  If particular rule is applied multiple times within one check then the check also stores a success rate and a number of applications

### Rules & Checks

| Rule | Related checks |Translations|
| ---- | -------------- |------------|
|[OrganizationReference.id.reference](OrganizationReference.id.reference)|[SupplierReference](SupplierReference)<br>[BuyerReference](BuyerReference)<br>[ProcuringEntityReference](ProcuringEntityReference)<br>[TenderersReference](TenderersReference)<br>[PayerReference](PayerReference)<br>[PayeeReference](PayeeReference)|✓|
|[OrganizationReference.name.consistent](OrganizationReference.name.consistent)|[SupplierNameConsistent](SupplierNameConsistent)<br>[BuyerNameConsistent](BuyerNameConsistent)<br>[ProcuringEntityNameConsistent](ProcuringEntityNameConsistent)<br>[TenderersNameConsistent](TenderersNameConsistent)<br>[PayerNameConsistent](PayerNameConsistent)<br>[PayeeNameConsistent](PayeeNameConsistent)|✓|
|[tender.status.coherent](tender.status.coherent)||✓|
|[awards[].status.coherent](awards[].status.coherent)||✓|
|[contracts[].status.coherent](contracts[].status.coherent)||✓|
|[milestone.status.coherent](milestone.status.coherent)|[milestone.status.coherent](MilestoneStatusCoherent)|✓|
|[tender.procurementMethod.numberOfTenderers.coherent](tender.procurementMethod.numberOfTenderers.coherent)||✓|
|[tender.numberOfTenderers.tenderers.consistent](tender.numberOfTenderers.tenderers.consistent)||✓|
|[roles.consistent](roles.consistent)|[tender.procuringEntity->roles.consistent](tender.procuringEntity->roles.consistent)<br>[buyer->roles.consistent](buyer->roles.consistent)<br>[contracts[].implementation.transactions[].payer->roles.consistent](contracts[].implementation.transactions[].payer->roles.consistent)<br>[contracts[].implementation.transactions[].payee->roles.consistent](contracts[].implementation.transactions[].payee->roles.consistent)<br>[tender.tenderers[]->roles.consistent](tender.tenderers[]->roles.consistent)<br>[awards[].suppliers[]->roles.consistent](awards[].suppliers[]->roles.consistent)|✓|
|[contracts[].awardID.reference](contracts[].awardID.reference)|[contracts[].awardID.reference](ContractsAwardReference)|✓|
|[dates.coherent](dates.coherent)|[dates.coherent](DatesCoherent)<br>[documents.dates.coherent](documents.dates.coherent)<br>[milestones.dates.coherent](milestones.dates.coherent)<br>[Period.coherent](PeriodCoherent)<br>[amendments.dates.coherent](amendments.dates.coherent)|✓|
|[tender.value.consistent](tender.value.consistent)||✓|
|[contracts.value.consistent](contracts.value.consistent)|[contracts.value.consistent](ContractsValueConsistent)|✓|
|[awards.value.consistent](awards.value.consistent)|[awards.value.consistent](AwardsValueConsistent)|
|[contracts[].implementation.transactions.value.consistent](contracts[].implementation.transactions.value.consistent)|[contracts[].implementation.transactions.value.consistent](ContractsImplementationTransactionsValueConsistent)|✓|
|[parties.roles.consistent](parties.roles.consistent)||✓|
|[Period.durationInDays.consistent](Period.durationInDays.consistent)|[Period.durationInDaysConsistent](PeriodDurationInDaysConsistent)|✓|
|[tender.milestones[].status.coherent](tender.milestones[].status.coherent)|[tender.milestones[].status.coherent](TenderMilestonesStatusCoherent)|
|[Value.realistic](Value.realistic)|[Value.realistic](ValueRealistic)|✓|

## Dataset level

*  [URL.availability](URL.availability)
*  [tender.mainProcurementCategory.distribution](tender.mainProcurementCategory.distribution)
*  [tender.value.distribution](tender.value.distribution)
*  [contracts.value.distribution](contracts.value.distribution)
*  [awards.value.distribution](awards.value.distribution)
*  [tender.value.repetition](tender.value.repetition)
*  [contracts.value.repetition](contracts.value.repetition)
*  [awards.value.repetition](awards.value.repetition)
*  [buyer.distribution](buyer.distribution)
*  [buyer.repetition](buyer.repetition)
*  [buyer.name.distribution](buyer.name.distribution)
*  [supplier.distribution](supplier.distribution) - right now it's a mess :)
*  [tender.status.distribution](tender.status.distribution)
*  [tender.procurementMethod.distribution](tender.procurementMethod.distribution)
*  [tender.awardCriteria.distribution](tender.awardCriteria.distribution)
*  [tender.submissionMethod.distribution](tender.submissionMethod.distribution)
*  [award.status.distribution](award.status.distribution)
*  [contract.status.distribution](contract.status.distribution)
*  [milestone.status.distribution](milestone.status.distribution)
*  [milestone.type.distribution](milestone.type.distribution)
*  [document.documentType.distribution](document.documentType.distribution)
*  [value.currency.distribution](value.currency.distribution)
*  [relatedProcesses.relation.distribution](relatedProcesses.relation.distribution)
*  [relatedProcesses.distribution](relatedProcesses.distribution)
*  [RelatedProcess.identifier.reference](RelatedProcess.identifier.reference)
*  [RelatedProcess.title.consistent](RelatedProcess.title.consistent)
*  [CODE.distribution](CODE.distribution)
*  [tender.id.unique](tender.id.unique)

## Time based

### Methodology
* Time-based checks provide an insight into how a particular dataset developed in time
  * whether contracting processes present in the old version of the dataset are not missing in the new version
  * whether each contracting process progressed as expected
* All checks are based on comparison of pairs of compiled releases from the old and new version of the same dataset
* Each pair is defined by its OCID so there will be as many comparisons as there are OCIDs that are present right once in both datasets
* One check is an aggregated result of all comparisons of the same type
* Each check has a value from 0 to 100%
  * the value is calculated as (Successful comparisons*100)/(Number of comparisons)
* The check will pass if the value is higher than a limit defined be each check separately

### Checks
[ocid.persistent](ocid.persistent)  
[tender.title.stable](tender.title.stable)  
[phase.stable](phase.stable)

# Frontend check categories

[Pie chart](Pie-chart)

*  [tender.mainProcurementCategory.distribution](tender.mainProcurementCategory.distribution)
*  [tender.status.distribution](tender.status.distribution)
*  [CODE.distribution](CODE.distribution)

[Bar chart](Bar-chart)

*  [tender.value.distribution](tender.value.distribution)
*  [contracts.value.distribution](contracts.value.distribution)
*  [awards.value.distribution](awards.value.distribution)
*  [buyer.distribution](buyer.distribution)

[Top 3](Top-3)

*  [tender.value.repetition](tender.value.repetition)
*  [contracts.value.repetition](contracts.value.repetition)
*  [awards.value.repetition](awards.value.repetition)

[x/y](x-over-y)

*  [URL.availability](URL.availability)
*  [RelatedProcess.identifier.reference](RelatedProcess.identifier.reference)
*  [RelatedProcess.title.consistent](RelatedProcess.title.consistent)

Undecided

*  [relatedProcesses.distribution](relatedProcesses.distribution)

# External

*  [Checks working list](https://docs.google.com/spreadsheets/d/1lto21oBMUclsKSuc4nITlUne01-iU8CS3zwV3OUi_7k/edit?usp=drive_web&ouid=113287917157612433395) (Google Sheets)
