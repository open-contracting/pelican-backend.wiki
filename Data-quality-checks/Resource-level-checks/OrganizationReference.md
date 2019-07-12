This rule can be applied to any instance of type `$ref: "#/definitions/OrganizationReference` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json)

It fails if

* organization does not have an `id` set
* parties array is not set
* parties array does not contain referenced organization

It passes if

* at least one organization exists in parties array with a proper id set

Metadata will contain

* path to a tested instance of OrganizationReference