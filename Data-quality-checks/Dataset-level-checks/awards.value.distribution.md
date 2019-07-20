# Short description

The sum of the top 1% of `awards[i].value` values is < 50% of the sum of all `awards[i].value` values.
If the `currency` value is not 'USD', convert the `amount` value to USD using the exchange rate on `date`

# Details

*  collect all `awards[i].value` values which has both `amount` and `currency` set
*  use this set of values as an input for the [values distribution calculation algorith](./value.distribution)