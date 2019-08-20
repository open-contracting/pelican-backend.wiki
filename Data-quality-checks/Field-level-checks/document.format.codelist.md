`format` of a `$ref: "#/definitions/Document"` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) must be a value from [IANA Media Types codelist](http://www.iana.org/assignments/media-types/) which is downloadable as multiple CSVs from a linked website.

The only exception is `offline/print` value which can be used if the described document is published offline

This check is applied to

*  planning.documents
*  tender.documents
*  awards.documents
*  contracts.documents
*  contracts.implementation.documents
*  planning.milestones.documents
*  tender.milestones.documents
*  contracts.milestones.documents
*  contracts.implementation.milestones.documents