This check can be calculated if and only if exists

* at least one instance of `contracts.implementation.transactions.payee`

Otherwise, the value is undefined.

Result of this check consists of the application of [OrganizationReference](./OrganizationReference.id.reference) rule on all `contracts[i].implementation.transactions[j].payee`