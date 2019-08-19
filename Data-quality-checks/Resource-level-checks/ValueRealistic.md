This check is calculated by application of [Value.realistic](./Value.realistic) rule on all instances of `$ref: "#/definitions/Value"` from

* tender.value
* tender.minValue
* awards[i].value
* contracts[i].value
* planning.budget.value
* contracts[i].implementation.transactions[j].value