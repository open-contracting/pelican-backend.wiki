# Short description

The sum of the top 1% of `contract.value` values is < 50% of the sum of all `contract.value` values.
If the `currency` value is not 'USD', convert the `amount` value to USD using the exchange rate on `date`

# Details

*  collect all contracts[i].values which has both value and currency set
*  convert all values to USD using compiled releases `date` field
    * if the `date` field is not present for a compiled release then those values that are not in USD are excluded from the calculation
    * if the `currency` is missing then such value is excluded from the calculation
*  calculate a total amount of all contracts as sum(contract.value.amount in USD)
*  sort values by the amount in descending order
*  calculate a share for
    * top 1% of prices
    * (1% - 5%> of prices 
    * (5% - 20%> of prices 
    * (20% - 50%> of prices 
    * (50% - 100%> of prices 
*  the above mentioned percentage is related to a sequence number not to a value
    * for example when we have 100 values and both the 5th and 6th is 100$ then the 5th goes to the interval (1% - 5%> and the 6th goes to the interval (5% - 20%>

The check will pass if
*  the share for top 1% of prices is less than 50% of the total amount

The check will fail if
*  the share for top 1% of prices is bigger or equal to 50% of the total amount

The value of this check is
*  100% if it passes
*  0% if it fails

Metadata
*  share on the total value for each interval
*  sample of 10 OCIDs from each interval and path to a specific contract value
    * one OCID can be in more intervals when it contains more contracts