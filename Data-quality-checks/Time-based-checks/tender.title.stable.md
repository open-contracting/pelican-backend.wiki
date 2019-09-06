This check controls whether all `ocid` present in both the old and new version of the dataset has a stable 'tender.title'

* take all `ocid` from the old version of the dataset
* if the `ocid` is present in the new version of the dataset and both have `tender.title` set
  * compare both values
  * the comparison is considered successful if both standardized values equal
    * the standardization removes all white spaces and converts everything to lower case

The check passes

* if the value of the check is 95% or higher