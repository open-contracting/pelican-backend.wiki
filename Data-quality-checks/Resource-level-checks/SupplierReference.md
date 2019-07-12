This check can be calculated if and only if exists

* non-empty 'awards' array that contains at least one award with non-empty 'suppliers' array

Otherwise, the value is undefined.

Result of this check consists of the application of [OrganizationReference](./OrganizationReference.id.reference) rule on all awards[i].suppliers[j]