# Short description

No value of `tender.mainProcurementCategory` occurs more than 95 % of the time.

# Details

*  calculate a share of all distinct non-empty and not null values present in `tender.mainProcurementCategory`

The check pass if 
*  none of the values occurs in more than 95%

The check fails if
* exists one value that occurs in more than 95%

The check is N/A
* if `tender.mainProcurementCategory` is present in zero compiledReleases

The value of this check is 
* 100% if it passes
* 0% if it fails

Metadata
* share of all distinct values present in `tender.mainProcurementCategory`
* reference to 100 sample resources that represents a category with most frequent `tender.mainProcurementCategory`