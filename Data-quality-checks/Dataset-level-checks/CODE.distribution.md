# Short description

1. Check frequencies of distinct values of enum field.
2. Return 0 if any of input values has frequency outside 0.1 % - 99 % range

# Details

This check works with fields that have a restricted number of values. Some of those values can be selected and tested whether its presence in a dataset has a frequency from the interval <0.1% - 99%>.   
It is not obligatory that at least one value must be tested. In such case, the check will always pass and the information we'll get is a distribution of enumeration values.

The check pass if

* all input values have a share from interval <0.1% - 99%>
or 
* if there is no input value

The check fails if

* share of at least one of the input values is outside the interval <0.1% - 99%>

The check is N/A

* if there is no value to be tested

The value of this check is

* 100% if it passes
* 0% if it fails

Metadata

* share of all enum values
* reference to up to 20 sample resources for each detected value with a share higher than 0%