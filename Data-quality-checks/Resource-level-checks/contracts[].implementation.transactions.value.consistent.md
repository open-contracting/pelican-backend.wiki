This rule can be applied if and only if

* for a particular contract exists non-empty `contracts[i].implementation.transactions` array
* ~~for a particular `contracts.awardID` exists exactly one item in `awards` array.~~
* all relevant values have `currency` and `amount` fields set
* all relevant values either have the same currency or can be converted to USD using `date` field
* relevant values
  * `contracts[i].value`
  * `contracts[i].implementation.transactions[j].value`

it passes if

* the sum of all relevant `contracts[i].implementation.transactions[j].value` is less or equal to `contracts[i].value`

Otherwise, it fails

Metadata

* path to the tested contract
* `contracts[i].value`
* sum `contracts[i].implementation.transactions[j].value`