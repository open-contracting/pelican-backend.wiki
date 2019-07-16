This check can be performed if at least one instance of `$ref: "#/definitions/Period` from [OCDS schema](http://standard.open-contracting.org/latest/en/release-schema.json) exists. Namely, it can be fields

* Tender.tenderPeriod
* Tender.enquiryPeriod
* Tender.awardPeriod
* Tender.contractPeriod
* Award.contractPeriod
* Contract.period

Otherwise, the value is undefined.

Result of this check consists of the application of [Period.coherent](/datlab/ocp/dqt/wikis/Data-quality-checks/Resource-level-checks/Period.coherent) rule on all instances of `Period`