# Checks

*  [Resource level checks](resource-level-checks)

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
