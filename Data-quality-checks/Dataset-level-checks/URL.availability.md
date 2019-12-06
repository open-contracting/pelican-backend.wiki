# Short description
A random sample of X values is taken and tested whether a GET request for each URL returns a non-error HTTP status (e.g. 2XX, 3XX).

# Details

*  select X (let's start with 100) random URLs from following arrays
    * planning.documents
    * tender.documents
    * awards[i].documents
    * contracts[i].documents
    * contracts.implementation.documents.url
    * contracts.milestones.documents.url
*  try a GET request for a given URL and store whether this call was succesfull or not

This check passes
*  if all GET requests finish successfully

This check fails
*  if at least one GET request fails

This check is N/A
*  if there is less then X URLs in the whole dataset

The value of this check is

* (100*number of successful requests)/X

Metadata
* identification of all tested URLs and resources to which particular URL belongs
* result of a GET request
    * faile/passed