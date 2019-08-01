# Short description

The 3 most frequent `tender.value.amount` and `tender.value.currency` combinations should appear in fewer than 10% of tenders.

# Details

*  collect all `tender.value` values which has both `amount` and `currency` set
*  use this set of values as an input for the [values repetition calculation algorith](./value.repetition)