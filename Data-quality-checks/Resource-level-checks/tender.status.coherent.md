This rule can be applied if and only if
*  `tender.status` is set and is `planning, planned, active, cancelled, unsuccessful` or `withdrawn`

Otherwise, the value is undefined.

It passes
*  if the compiled release does not contain any `awards` or `contracts`. These arrays are blank (unset, empty or null)

It fails
*  if the length of `awards` or `contracts` is > 0

Metadata
*  `awards` size
*  `contracts` size