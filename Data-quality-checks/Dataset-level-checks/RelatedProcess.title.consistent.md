# Short description

If its `scheme` is `ocid`, and its `identifier` value matches the `ocid` of another compiled release, then its `title` value is equal to the `tender.title` of the match

# Details

* Search for pairs of processes that are related. 
* take all instances of `#/definitions/RelatedProcess` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) that have `scheme` set to `ocid`
  * search in `relatedProcesses`
  * search in `contracts[i].relatedProcesses`
* find its related process in a dataset
  * Two processes are related when `relatedProcess.identifier` of one equals `ocid` of another.
* for each pair of related processes test whether their titles equals

This check passes

* if all pairs of related processes have equal titles

This check fails

* if at least one pair of related processes do not have equal titles

This check is N/A

* if there is no pair of related processes in a dataset

The value of this check is

* (100 * number of pairs with equal titles)/total count of tested pairs of related processes

Metadata

* up to 100 pairs of `ocid` for both results pass and fail
* for each example it's result
  * failed/passed
* total number of tester pairs
* total number of pairs that passed
* total number of pairs that failed

