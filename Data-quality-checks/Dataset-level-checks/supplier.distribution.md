# Short description

1. Get a number of distinct `ocid`'s per supplier (identified by awards[i].suppliers[j].identifier.scheme and awards[i].suppliers[j].identifier.identifier.id)
2. Check if the share of the largest supplier is 1 % < share < 50 % of all OCIDs
3. Check if the total share of all suppliers with 1 `ocid` only is 0 % < share < 50 % of all OCIDs

# Details

This check can be evaluated only if a dataset contains at least 1000 resources that contain at least one supplier that has both fields `identifier.id` and `identifier.scheme` set

Otherwise, the check is N/A

* Get a total number of suppliers from a dataset
  * 
* Get a number of distinct `ocid` per supplier.
  * supplier is identified by a unique combination of `buyer.identifier.id` and `buyer.identifier.scheme`

The check passes
* number of distinct `ocid` for a buyer with the highest number of distinct `ocid` is 
  * bigger than `0,01 x total number of distinct ocid from a dataset`
  * lower than `0,5 x total number of distinct ocid from a dataset`
* total count of distinct `ocid` of all buyers with only 1 `ocid` is lower than `0,5 x total number of distinct ocid from a dataset`

The check fails
* if at least one of the two above-described rules for passage fails

Metadata
* total number of distinct `ocid` for groups of buyers that have
  * 1 ocid
  * 2 - 20 ocids
  * 21 - 50 ocids
  * 51 - 100 ocids
  * 100+ 
* reference to up to 20 compiled releases belonging to buyers with only one ocid
* reference to up to 20 compiled releases belonging to the buyer with the highest number of ocids