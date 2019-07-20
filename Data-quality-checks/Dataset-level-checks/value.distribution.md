This algorithm evaluates a distribution of instances of objects of type `$ref: "#/definitions/Value` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json)

*  get a set of instances of type `$ref: "#/definitions/Value` 
*  convert all values to USD using compiled releases `date` field
    * if the `date` field is not present for a compiled release then those values that are not in USD are excluded from the calculation
    * if the `currency` is missing then such value is excluded from the calculation
    * if the `amount` is missing then such value is excluded from the calculation
*  calculate a total amount of all values as sum(value.amount in USD)
*  sort values by the amount in descending order
*  calculate a share for
    * top 1% of values
    * (1% - 5%> of values
    * (5% - 20%> of values 
    * (20% - 50%> of values
    * (50% - 100%> of values  
*  the above mentioned percentage is related to a sequence number not to a value
    * for example when we have 100 values and both the 5th and 6th is 100$ then the 5th goes to the interval (1% - 5%> and the 6th goes to the interval (5% - 20%>

The check will pass if
*  the share for top 1% of values is less than 50% of the total amount

The check will fail if
*  the share for top 1% of values is bigger or equal to 50% of the total amount

The value of this check is
*  100% if it passes
*  0% if it fails

Metadata
*  share on the total value for each interval
*  sample of 10 tender ids from each interval and path to a specific contract value