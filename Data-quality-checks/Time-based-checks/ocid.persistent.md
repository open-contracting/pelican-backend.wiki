This check controls whether all `ocid` present in the old version of the dataset is also present in the new version.

* take all `ocid` from the old version of the dataset
* one by one check that the `ocid` is present in the new version of the dataset
* each comparison passes if the `ocid` is present in both versions of the dataset

The check passes
* if the value of the check is 100%