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
|[OrganizationReference.id.reference](OrganizationReference.id.reference)|[SupplierReference](SupplierReference)<br>[BuyerReference](BuyerReference)<br>[ProcuringEntityReference](ProcuringEntityReference)<br>[TenderersReference](TenderersReference)<br>[PayerReference](PayerReference)<br>[PayeeReference](PayeeReference)|✓|
|[OrganizationReference.name.consistent](OrganizationReference.name.consistent)|[SupplierNameConsistent](SupplierNameConsistent)<br>[BuyerNameConsistent](BuyerNameConsistent)<br>[ProcuringEntityNameConsistent](ProcuringEntityNameConsistent)<br>[TenderersNameConsistent](TenderersNameConsistent)<br>[PayerNameConsistent](PayerNameConsistent)<br>[PayeeNameConsistent](PayeeNameConsistent)|✓|
|[tender.status.coherent](tender.status.coherent)||✓|
|[awards[].status.coherent](awards[].status.coherent)||✓|
|[contracts[].status.coherent](contracts[].status.coherent)||✓|
|[milestone.status.coherent](milestone.status.coherent)|[milestone.status.coherent](MilestoneStatusCoherent)|✓|
|[tender.procurementMethod.numberOfTenderers.coherent](tender.procurementMethod.numberOfTenderers.coherent)||✓|
|[tender.numberOfTenderers.tenderers.consistent](tender.numberOfTenderers.tenderers.consistent)||✓|
|[roles.consistent](roles.consistent)|[tender.procuringEntity->roles.consistent](tender.procuringEntity->roles.consistent)<br>[buyer->roles.consistent](buyer->roles.consistent)<br>[contracts[].implementation.transactions[].payer->roles.consistent](contracts[].implementation.transactions[].payer->roles.consistent)<br>[contracts[].implementation.transactions[].payee->roles.consistent](contracts[].implementation.transactions[].payee->roles.consistent)<br>[tender.tenderers[]->roles.consistent](tender.tenderers[]->roles.consistent)<br>[awards[].suppliers[]->roles.consistent](awards[].suppliers[]->roles.consistent)|✓|
|[contracts[].awardID.reference](contracts[].awardID.reference)|[contracts[].awardID.reference](ContractsAwardReference)|✓|
|[dates.coherent](dates.coherent)|[dates.coherent](DatesCoherent)<br>[documents.dates.coherent](documents.dates.coherent)<br>[milestones.dates.coherent](milestones.dates.coherent)<br>[Period.coherent](PeriodCoherent)<br>[amendments.dates.coherent](amendments.dates.coherent)|✓|
|[tender.value.consistent](tender.value.consistent)||✓|
|[contracts.value.consistent](contracts.value.consistent)|[contracts.value.consistent](ContractsValueConsistent)|✓|
|[awards.value.consistent](awards.value.consistent)|[awards.value.consistent](AwardsValueConsistent)|
|[contracts[].implementation.transactions.value.consistent](contracts[].implementation.transactions.value.consistent)|[contracts[].implementation.transactions.value.consistent](ContractsImplementationTransactionsValueConsistent)|✓|
|[parties.roles.consistent](parties.roles.consistent)||✓|
|[Period.durationInDays.consistent](Period.durationInDays.consistent)|[Period.durationInDaysConsistent](PeriodDurationInDaysConsistent)|✓|
|[tender.milestones[].status.coherent](tender.milestones[].status.coherent)|[tender.milestones[].status.coherent](TenderMilestonesStatusCoherent)|
|[Value.realistic](Value.realistic)|[Value.realistic](ValueRealistic)|✓|
|||
|||
|||