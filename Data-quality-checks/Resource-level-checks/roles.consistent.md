This rule can be applied to any instance of  `$ref: "#/definitions/OrganizationReference` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) if it has `id` set and exactly one reference with a given `id` exists in `parties` array.

Otherwise, the value is undefined.

It fails if

* referenced organization from `parties` does not have a given role within its roles

It passes if

* referenced organization from `parties` has a given role set

Metadata

* organization.id
* expected role
* referenced organization from parties array
* identification of a resource