The algorithm for changing a Ceylon version (not just for the distribution but *any* version) to an OSGi compatible version is the following:

 1. split the Ceylon version on `.` and `-` and on any switch from letter to digit or vice-versa
 2. make sure the first 3 parts are numbers, if not, insert enough "0"s before the first non-number part or on the end to get to 3
 3. for each part after the first 3 that is a number left pad with 0s to 3 digits (3 should be enough, right?) and prefix with the letter `n`
 4. for each part consisting of letters look the text up in the [qualifier table](https://github.com/ceylon/ceylon/issues/6006#issuecomment-237635274) and if found replace the text with the index in the table, if not found replace with `qualifiers.size() + "-" + part`
 5. join all the parts together separating the first 4 by a dot `.` and all the rest by a dash `-`
 6. finally add dot 5 dash (`.5-`) and the timestamp (the `.5` is to make sure that a version that has no qualifier will be in 5th place, same as `ga` and `final`. And the `-` before the timestamp is to make sure that timestamps will always come before any other part because the parts are separated by dots and `-` < `.`)

This should be good enough to create OSGi versions that in almost all cases follow the same ordering as the Ceylon versions.

So as an example "1.1-RC2" following those rules becomes (step by step):

 1. `[ "1", "1", "RC", "2" ]`
 2. `[ "1", "1", "0", "RC", "2" ]`
 3. `[ "1", "1", "0", "RC", "n002" ]`
 4. `[ "1", "1", "0", "3", "n002" ]`
 5. `"1.1.0.3-n002"`
 6. `"1.1.0.3-n002-6-<timestamp>"`

Following the same rules:

Ceylon|OSGi|
------------|----------------|
1.15.xyz|1.15.0.8-xyz-6-[timestamp]|
1.1-rc|1.1.0.3-6-[timestamp]|
23.108.5.337.4|23.108.5.337-n004-6-[timestamp]|
abc|0.0.0.8-abc-6-[timestamp]|

Edit 2016/08/16: changed the rule about how to join all the parts together  
Edit 2016/09/27: fixed the timestamp suffix numbering  
Edit 2016/10/19: added `n` prefix for numbers in the qualifier
