`description` of a `$ref: "#/definitions/Document"` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) are recommended to not exceed 250 words. This check will fail if the `description` exceeds this length.

This check is applied to

* planning.documents
* tender.documents
* awards.documents
* contracts.documents
* contracts.implementation.documents
* planning.milestones.documents
* tender.milestones.documents
* contracts.milestones.documents
* contracts.implementation.milestones.documents