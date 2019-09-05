# Methodology
* Field to be checked is defined using a path
  * e.g. 'awards.suppliers.identifier'
* If some field on a path is an array the check is performed on one resource as many times as is the number of instances in the array
  * for example `awards.suppliers.identifier` will be calculated 9x for a compiled release containing three awards all containing three suppliers
* Each particular check can be performed when the parent object is present
  * `awards.suppliers.identifier` can be performed only when at least one supplier instance is present
* For each check there are only two options Passed and Failed
* Check can consist of an application of multiple different rules
* For nodes of type Object and Array the check consists of two rules
  * is a node present?
  * is a node non-empty?
* For leaves also a more complicated rule can be defined. The only restriction is that no data from other nodes or leaves can be used to calculate it
  * is the integer non-negative?
  * is the value a two-letter lowercase ISO639-1 code?
* All rules defined within a check has to pass otherwise the check fails
* Check result has to identify which rule failed

# Checks
[ocid.prefix](./Field-level-checks/ocid.format)  
[non-negative](./Field-level-checks/non-negative)  
[date-time.realistic](./Field-level-checks/date-time.realistic)  
[language.codelist](./Field-level-checks/language.codelist)  
[email.format](./Field-level-checks/email.format)  
[telephone.format](./Field-level-checks/telephone.format)  
[document.description.length](./Field-level-checks/document.description.length)   
[documentType.coherent](./Field-level-checks/documentType.coherent)   
[document.format.codelist](./Field-level-checks/document.format.codelist)   
[Identifier.scheme.codelist](./Field-level-checks/Identifier.scheme.codelist)

