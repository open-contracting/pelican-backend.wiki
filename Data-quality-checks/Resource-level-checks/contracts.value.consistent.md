This rule can be applied if and only if 
*  for a particular `contracts.awardID` exists exactly one item in `awards` array.
*  all relevant values have `currency` and `amount` fields set
*  all relevant values either have the same currency or can be converted to USD using `date` field
*  relevant values
    *  `award.value`
    *  `contracts[i].value` for all contracts that have a particular awardID set

it passes if
*  the sum of all relevant `contracts[i].value` does not differ from the matching `awards.value` by more than 50 %

if fails if
*  the sum of all relevant `contracts[i].value` differs from the matching `awards.value` by more than 50 %

Metadata
*  awardID
*  `awards.value`
*  sum `contracts[i].value`