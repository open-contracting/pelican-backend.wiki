# Short description

The 3 most frequent `contracts[i].value.amount` and `contracts[i].value.currency` combinations should appear in fewer than 10% of contracts.

# Details

*  collect all `contracts[i].value` values which has both `amount` and `currency` set
*  use this set of values as an input for the [values repetition calculation algorith](./value.repetition)