This rule can be applied to any member of `parties` array which has one of the following roles set: `procuringEntity`, `tenderer`,`supplier`,`payer`,`payee`

It passes if
* If one of these roles is set and there exists a proper `$ref: "#/definitions/OrganizationReference` to this party.

|Role|OrganizationReference|
|----|---------------------|
|procuringEntity|`tender.procuringEntity`|
|tenderer|any member of `tender.tenderer[]`|
|supplier|any member of `awards[i].suppliers[]`|
|payer|any member of `contracts[i].implementation.transactions[j].payer`|
|payee|any member of `contracts[i].implementation.transactions[j].payee`|

It fails
* If a proper `$ref: "#/definitions/OrganizationReference` to this party does not exists

Metadata
* path to a tested party
* party role that was examined
* identification of a resource