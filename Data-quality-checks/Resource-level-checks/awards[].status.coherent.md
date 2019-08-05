This rule can be applied on any instance of type `$ref: "#/definitions/Award` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if and only if

* particular award has a `status` set and `status` is `pending, cancelled, unsuccessful`

Otherwise, the value is undefined.

It passes

* if no `contracts[i].awardID` matches the award's `id`

It fails

* if at least one `contracts[i].awardID` matches the award's `id`

Metadata

* path to a particular `award`, it's `id` and whether the application faile or passed