# Methodology
*  Each check consists of 1..N applications of a particular rule
*  Specific rule can be applied multiple times if the resource contains several fields of the same type or if some field contains array of multiple instances.
*  The check passes if all applications of a particular rule pass
*  The check fails if any application of the rule fails
*  There exists a separate status for resources where no application of the rule can be performed
*  All rule application results must be stored identifying data that were tested
*  If particular rule is applied multiple times within one check then the check also stores a success rate and a number of applications

# Rules & Checks

| Rule | Related checks |Translations|
| ---- | -------------- |------------|
|[OrganizationReference.id.reference](Resource-level-checks/OrganizationReference.id.reference)|[SupplierReference](./Resource-level-checks/SupplierReference)<br>[BuyerReference](./Resource-level-checks/BuyerReference)<br>[ProcuringEntityReference](./Resource-level-checks/ProcuringEntityReference)<br>[TenderersReference](./Resource-level-checks/TenderersReference)<br>[PayerReference](./Resource-level-checks/PayerReference)<br>[PayeeReference](./Resource-level-checks/PayeeReference)|✓|
|[OrganizationReference.name.consistent](Resource-level-checks/OrganizationReference.name.consistent)|[SupplierNameConsistent](./Resource-level-checks/SupplierNameConsistent)<br>[BuyerNameConsistent](./Resource-level-checks/BuyerNameConsistent)<br>[ProcuringEntityNameConsistent](./Resource-level-checks/ProcuringEntityNameConsistent)<br>[TenderersNameConsistent](./Resource-level-checks/TenderersNameConsistent)<br>[PayerNameConsistent](./Resource-level-checks/PayerNameConsistent)<br>[PayeeNameConsistent](./Resource-level-checks/PayeeNameConsistent)|✓|
|[tender.status.coherent](Resource-level-checks/tender.status.coherent)||✓|
|[awards[].status.coherent](Resource-level-checks/awards[].status.coherent)||✓|
|[contracts[].status.coherent](Resource-level-checks/contracts[].status.coherent)||✓|
|[milestone.status.coherent](Resource-level-checks/milestone.status.coherent)|[milestone.status.coherent](./Resource-level-checks/MilestoneStatusCoherent)|✓|
|[tender.procurementMethod.numberOfTenderers.coherent](Resource-level-checks/tender.procurementMethod.numberOfTenderers.coherent)||✓|
|[tender.numberOfTenderers.tenderers.consistent](Resource-level-checks/tender.numberOfTenderers.tenderers.consistent)||✓|
|[roles.consistent](Resource-level-checks/roles.consistent)|[tender.procuringEntity->roles.consistent](Resource-level-checks/tender.procuringEntity->roles.consistent)<br>[buyer->roles.consistent](Resource-level-checks/buyer->roles.consistent)<br>[contracts[].implementation.transactions[].payer->roles.consistent](Resource-level-checks/contracts[].implementation.transactions[].payer->roles.consistent)<br>[contracts[].implementation.transactions[].payee->roles.consistent](Resource-level-checks/contracts[].implementation.transactions[].payee->roles.consistent)<br>[tender.tenderers[]->roles.consistent](Resource-level-checks/tender.tenderers[]->roles.consistent)<br>[awards[].suppliers[]->roles.consistent](Resource-level-checks/awards[].suppliers[]->roles.consistent)|✓|
|[contracts[].awardID.reference](Resource-level-checks/contracts[].awardID.reference)|[contracts[].awardID.reference](./Resource-level-checks/ContractsAwardReference)|✓|
|[dates.coherent](Resource-level-checks/dates.coherent)|[dates.coherent](./Resource-level-checks/DatesCoherent)<br>[documents.dates.coherent](./Resource-level-checks/documents.dates.coherent)<br>[milestones.dates.coherent](./Resource-level-checks/milestones.dates.coherent)<br>[Period.coherent](./Resource-level-checks/PeriodCoherent)<br>[amendments.dates.coherent](./Resource-level-checks/amendments.dates.coherent)|✓|
|[tender.value.consistent](Resource-level-checks/tender.value.consistent)||✓|
|[contracts.value.consistent](Resource-level-checks/contracts.value.consistent)|[contracts.value.consistent](./Resource-level-checks/ContractsValueConsistent)|✓|
|[awards.value.consistent](Resource-level-checks/awards.value.consistent)|[awards.value.consistent](./Resource-level-checks/AwardsValueConsistent)|
|[contracts[].implementation.transactions.value.consistent](Resource-level-checks/contracts[].implementation.transactions.value.consistent)|[contracts[].implementation.transactions.value.consistent](./Resource-level-checks/ContractsImplementationTransactionsValueConsistent)|✓|
|[parties.roles.consistent](Resource-level-checks/parties.roles.consistent)||✓|
|[Period.durationInDays.consistent](Resource-level-checks/Period.durationInDays.consistent)|[Period.durationInDaysConsistent](./Resource-level-checks/PeriodDurationInDaysConsistent)|✓|
|[tender.milestones[].status.coherent](Resource-level-checks/tender.milestones[].status.coherent)|[tender.milestones[].status.coherent](./Resource-level-checks/TenderMilestonesStatusCoherent)|
|[Value.realistic](Resource-level-checks/Value.realistic)|[Value.realistic](./Resource-level-checks/ValueRealistic)|✓|
|||
|||
|||