This algorithm evaluates a distribution of instances of objects of type `$ref: "#/definitions/Value` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json)

*  get a set of instances of type `$ref: "#/definitions/Value`
    *  if the `amount` is missing then such value is excluded from the calculation
    *  if the `currency` is missing then such value is excluded from the calculation
*  calculate a frequency of occurrence of 3 most frequent `value.amount` and `value.currency` combinations

This check will pass if
*  overall frequency of top 3 combinations is less than 10%

This check will fail if
*  overall frequency of top 3 combinations is 10% or more

Metadata
*  frequency of occurrence of 3 most frequent `value.amount` and `value.currency` combinations
*  up to ten representatives (compiled releases) of all three critical combinations