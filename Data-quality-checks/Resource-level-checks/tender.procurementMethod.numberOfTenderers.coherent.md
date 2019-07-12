This rule can be applied if and only if
*  `tender.procurementMethod` is `direct`
*  `tender.numberOfTenderers` is set

Otherwise, the value is undefined.

It passes 
*  if `tender.numberOfTenderers` is `0` or `1`.

It fails 
*  if `tender.numberOfTenderers` is > `1`.

Metadata
*  numberOfTenderers