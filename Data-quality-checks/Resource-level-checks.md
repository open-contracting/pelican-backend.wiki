# Methodology
*  Each check consists of 1..N applications of a particular rule
*  Specific rule can be applied multiple times if the resource contains several fields of the same type or if some field contains array of multiple instances.
*  The check passes if all applications of a particular rule pass
*  The check fails if any application of the rule fails
*  There exists a separate status for resources where no application of the rule can be performed
*  All rule application results must be stored identifying data that were tested
*  If particular rule is applied multiple times within one check then the check also stores a success rate and a number of applications

# Rules
*  [OrganizationReference.id.reference](Data-quality-checks/Resource-level-checks/OrganizationReference.id.reference)
