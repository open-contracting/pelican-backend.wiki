This rule can be applied on any instance of type `$ref: "#/definitions/Contract"` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json)

It fails if

* `awardID` is not set for a particular contract
* `awards` array is not set
* `awards` array does not contain referenced item
* `awards` array contains multiple items with referenced `id`

It passes if

* `awards` array contains exactly one item with a proper `id` set

Metadata
* path to a tested instance of `$ref: "#/definitions/Contract"`

