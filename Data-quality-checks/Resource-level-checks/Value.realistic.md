This rule can be applied to any instance of `$ref: "#/definitions/Value"` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if it has `amount` and `currency` set and if `currency` is either USD or is convertible to USD using releases `date` field

Otherwise, the value is undefined

It passes if
* -5 billion USD <= `amount` <= 5 billion USD

If fails if 
* -5 billion USD > `amount`  or `amount` > 5 billion USD