This check controls that each OCID in the new dataset has the same or higher number of `planning`, `tender`, `awards` and `contracts` objects than in the old dataset.

* take all `ocid` from the old version of the dataset
* if the `ocid` is present in the new version check that
  * `planning` exist in the new version if it existed in the old version
  * `tender` exist in the new version if it existed in the old version
  * size of `awards` in the new version is higher or equal to the size of `awards` in the old version
  * size of `contracts` in the new version is higher or equal to the size of `cotnracts` in the old version
* the comparison fails if at least one of the above-described comparisons fails

The check passes

* if the value of the check is 100% or higher

Metadata
* planningPresentOld (bolean)
* planningPresentNew (bolean)
* tenderPresentOld (bolean)
* tenderPresentNew (bolean)
* numberOfAwardsOld
* numberOfAwardsNew
* numberOfContractsOld
* numberOfContractsNew