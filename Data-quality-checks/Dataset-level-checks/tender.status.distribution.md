# Short description

1) Check frequencies of distinct statuses. 
2) Return 0 if any of these has frequency outside 0.1 % - 99 % range: active, complete.

# Details

* `tender.status` is an enum containing values `planning,planned,active,cancelled,unsuccessful,complete,withdrawn`
* calculate a share of all enum values for all non-empty and not null values present in `tender.status`

The check pass if

* both statuses `active` and `complete` has a share from interval <0.1% - 99%>

The check fails if

* share of `active` or `complete` status is outside the interval <0.1% - 99%>

The check is N/A

* if `tender.status` is present in zero compiledReleases

The value of this check is

* 100% if it passes
* 0% if it fails

Metadata

* share of all enum values present
* reference to up to 20 sample resources for each `status` with a share higher than 0%