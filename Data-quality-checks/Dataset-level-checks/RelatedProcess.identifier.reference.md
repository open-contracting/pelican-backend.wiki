# Short description

If its `scheme` is `ocid`, then its `identifier` value matches the `ocid` of another compiled release

# Details

Collect all instances of `#/definitions/RelatedProcess` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) that have `scheme` set to `ocid`. Such instances can appear in
* all instances in `relatedProcesses`
* all instances in `contracts[i].relatedProcesses`

This check passes

* if all related processes exist within a dataset. This means for each relatedProcess there exists a compiled release that has `ocid` equal to `relatedProcess.identifier`

This check fails

* if the dataset does not contain all the relatedProcesses

This check is N/A

* if there is no `#/definitions/RelatedProcess` instance

The value of this check is

* (100 * number of existing relatedProcesses)/total count of tested instances

Metadata

* up to 100 identification of tested instances of `#/definitions/RelatedProcess` for both results pass and fail
* for each example it's result
  * failed/passed
* total number of tester instances
* total number of instances that passed
* total number of instances that failed

