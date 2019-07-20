This rule can be applied if and only if 
* `tender.tenderers` is set and is an array
* `tender.numberOfTenderers` is set and is an int  

Otherwise, the value is undefined.

It passes 
*  if the length of the array `tender.tenderers` is equal to `tender.numberOfTenderers`

It fails 
* if the length of the array `tender.tenderers` differs from  `tender.numberOfTenderers`

Metadata
*  numberOfTenderers
*  whole `tenderers` array