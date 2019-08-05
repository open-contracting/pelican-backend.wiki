This rule can be applied on any instance of type `$ref: "#/definitions/Contract` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if and only if

* particular contract has a `status` set and `status` is `pending, cancelled`

Otherwise, the value is undefined.

It passes

* the contract's `implementation.transactions` array is missing or empty

It fails

* the contract's `implementation.transactions` is present and it's length > 0

Metadata

* path to a particular `contract`, length of `implementation.transactions` and whether the application failed or passed