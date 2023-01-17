# Checks

*  [Resource level checks](resource-level-checks)
*  [Dataset level checks](dataset-level-checks)

## Time based checks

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
