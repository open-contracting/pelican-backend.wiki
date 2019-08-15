This rule can be applied on any instance of type `$ref: "#/definitions/Milestone"` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if and only if

* particular milestone has a `status` set and `status` is `scheduled` or `notMet`

Otherwise, the value is undefined.

It passes

* for a given milestone `dateMet` is not set or empty

It fails

* for a given milestone `dateMet` is set

Metadata

* path to a particular `milestone` it's `status` and whether the application faile or passed