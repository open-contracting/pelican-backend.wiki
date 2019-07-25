This rule can be applied if and only if

* `tender.value` is set
* `planning.budget.amount` is set
*  both values are positive or both values are negative
*  both values have both `amount` and `currency` fields set
*  both values either have the same currency or can be converted to USD using `date` field

Otherwise, the value is undefined.

It passes

*  if `tender.value` does not differ from `planning.budget.amount` by more than 50 %
    * 100% - `planning.budget.amount`

It fails

* if `tender.value` differs from `planning.budget.amount` by more than 50 %

Metadata

* `tender.value`
* `planning.budget.amount`