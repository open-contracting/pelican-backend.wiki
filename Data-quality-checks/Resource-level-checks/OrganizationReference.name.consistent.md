This rule can be applied to any instance of  `$ref: "#/definitions/OrganizationReference` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if it has `id` set and exactly one reference with a given `id` exists in `parties` array. Also, the name of the  OrganizationReference must be set.

Otherwise, the value is undefined.

It fails if

* the name of the referenced organization from `parties` does not equal the organization's name

It passes if

* the name of the referenced organization from `parties` equals the organization's name

Metadata

* organization.id
* expected name
* referenced organization from parties array
* identification of a resource