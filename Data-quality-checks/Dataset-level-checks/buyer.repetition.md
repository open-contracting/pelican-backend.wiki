# Short description

1. Get a number of distinct `ocid`'s per buyer (identified by buyer.identifier.scheme and buyer.identifier.id)
2. Check if the share of the largest buyer on a total number of compiled releases is 1% < share < 50%

# Details

This check can be evaluated only if a dataset contains at least 1000 resources that have both fields `buyer.identifier.id` and `buyer.identifier.scheme` set

Otherwise, the check is N/A

* Get a total number of distinct `ocid` from a dataset
  * get only `ocid` that has identifiable `buyer` (`buyer.identifier.id` and `buyer.identifier.scheme` is set)
* Get a number of distinct `ocid` per buyer.
  * buyer is identified by a unique combination of `buyer.identifier.id` and `buyer.identifier.scheme`

The check passes if

* number of distinct `ocid` for a buyer with the highest number of distinct `ocid` is
  * bigger than `0,01 x total number of distinct ocid with identifiable buyer`
  * lower than `0,5 x total number of distinct ocid with identifiable buyer`

The check fails
* if the share of the biggest buyer on the total number of compiled releases is not within interval <1%-50%)

Metadata
* for the biggest buyer
  * `buyer.identifier.id` and `buyer.identifier.scheme`
  * number of compiledReleases belonging to this buyer
  * share on total number of distinct compiled releases with an identifiable buyer 
* total number of distinct compiled releases with an identifiable buyer
* reference to up to 20 compiled releases belonging to the biggest buyer