This rule can be applied on any instance of type `$ref: "#/definitions/Period` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if it has both fields `startDate` and `endDate` set.

It fails if

* `startDate` > `endDate`

It passes if

* `startDate` <= `endDate`

Metadata will contain

* path to a tested instance of `Period`