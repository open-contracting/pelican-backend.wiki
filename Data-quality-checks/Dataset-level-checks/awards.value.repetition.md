# Short description

The 3 most frequent `awards[i].value.amount` and `awards[i].value.currency` combinations should appear in fewer than 10% of awards.

# Details

*  collect all `awards[i].value` values which has both `amount` and `currency` set
*  use this set of values as an input for the [values repetition calculation algorith](./value.repetition)