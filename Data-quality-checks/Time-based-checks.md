# Methodology
* Time-based checks provide an insight into how a particular dataset developed in time
  * whether contracting processes present in the old version of the dataset are not missing in the new version
  * whether each contracting process progressed as expected
* All checks are based on comparison of pairs of compiled releases from the old and new version of the same dataset
* Each pair is defined by its OCID so there will be as many comparisons as there are OCIDs that are present right once in both datasets
* One check is an aggregated result of all comparisons of the same type
* Each check has a value from 0 to 100%
  * the value is calculated as (Successful comparisons*100)/(Number of comparisons)
* The check will pass if the value is higher than a limit defined be each check separately

# Checks
[ocid.persistent](./Time-based-checks/ocid.persistent)  
[tender.title.stable](./Time-based-checks/tender.title.stable)  
[phase.stable](./Time-based-checks/phase.stable)