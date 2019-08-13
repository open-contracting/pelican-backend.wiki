This rule can be applied to any instance of type `$ref: "#/definitions/Period` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if and only if the instance has either `startDate`,`endDate` and `durationInDays` set or `startDate`, `maxExtentDate` and `durationInDays` set.

It passes if

* `durationInDays` equals to the difference between `startDate` and `endDate`.

or
* if `endDate` is not set then `durationInDays` equals to the difference between `startDate` and `maxExtentDate`.

Otherwise, it fails

Metadata will contain

* path to a tested instance of Period