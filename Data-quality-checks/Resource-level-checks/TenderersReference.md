This check can be calculated if and only if exists

* `tender` object that contains non-empty `tenderers` array

Otherwise, the value is undefined.

Result of this check consists of the application of [OrganizationReference](./OrganizationReference.id.reference) rule on all tender.tenderers[i]