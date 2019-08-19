If the `documentType` value is a code in the extended [documentType codelist](https://github.com/open-contracting/standard/blob/1.1-dev/standard/schema/codelists/documentType.csv), and the Section for the code is non-empty, then the Section must include a section of OCDS document where the document is published - `planning`,`tender`,`award`,`contract`,`implementation`

This check is evaluated for all instances of 

|Field|Section that must be included|
|-----|-----------------------------|
|planning.documents|planning|
|tender.documents|tender|
|awards.documents|award|
|contracts.documents|contract|
|contracts.implementation.documents|implementation|




