This rule can be applied if and only if

*  `buyer.id` field is set

Otherwise, the value is undefined.

It fails if
*  parties array is not set
*  parties array does not contain referenced organization
*  none of the referenced organizations (theoretically there can be multiple organizations with the same id which is a different error) has `buyer` in its `roles`

It passes if
*  at least one organization exists in parties array with a proper id set and `buyer` role set

Metadata
*  buyer.id
*  whole relevant organizations from parties array