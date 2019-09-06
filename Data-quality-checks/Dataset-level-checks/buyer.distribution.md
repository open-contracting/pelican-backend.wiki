# Short description

1. Get a number of distinct `ocid`'s per buyer (identified by buyer.identifier.scheme and buyer.identifier.id)
2. Check if the total share of all buyers with 1 `ocid` only is 0 % < share < 50 % of all OCIDs

# Details

This check can be evaluated only if a dataset contains at least 1000 resources that have both fields `buyer.identifier.id` and `buyer.identifier.scheme` set

Otherwise, the check is N/A

* Get a total number of distinct `ocid` from a dataset
  * get only `ocid` that has identifiable `buyer` (`buyer.identifier.id` and `buyer.identifier.scheme` is set)
* Get a number of distinct `ocid` per buyer.
  * buyer is identified by a unique combination of `buyer.identifier.id` and `buyer.identifier.scheme`

The check passes

* total count of distinct `ocid` of all buyers with only 1 `ocid` is lower than `0,5 x total number of distinct  ocid with identifiable buyer`

The check fails
* if the share of single `ocid` buyers on the total number of compiled releases reaches 50%

Metadata
* total number of distinct `ocid` for groups of buyers that have
  * 1 ocid
  * 2 - 20 ocids
  * 21 - 50 ocids
  * 51 - 100 ocids
  * 100+ 
* total number of ocids with identifiable buyer
* reference to up to 20 compiled releases belonging to buyers with only one ocid