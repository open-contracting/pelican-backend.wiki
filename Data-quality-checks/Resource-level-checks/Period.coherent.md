This rule can be applied to any instance of type `$ref: "#/definitions/Period` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if both fields `startDate` and `endDate` are set

It fails if

* `startDate` > `endDate`

It passes if

* `startDate` <= `endDate`

Metadata will contain

* path to a tested instance of `Period`