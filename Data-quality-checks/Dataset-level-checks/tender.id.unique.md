# Short description

tender.id is unique within the whole dataset

# Details

* for each compiled release verify that its `tender.id` is unique within the dataset
* such releases that do not have `tender.id` set are excluded from this calculation

The check will pass if

* 100% tender ids are unique

The check will fail if

* there is at least one `id` that occurs at least twice

This check is N/A

* if there is no compiled release having `tender.id` set

The value of this check is

* (100*number of compiled releases with unique `tender.id`)/(number of compiled releases with `tender.id` set)

Metadata

* up to 100 sample `tender.id` values that occurred more than once and `ocid`s that contains given duplicated `tender.id` 