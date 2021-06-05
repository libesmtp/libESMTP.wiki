# Version Numbering

libESMTP version numbering uses the pattern major.minor.revision where each
number is determined by the following policy.

* major -- will be incremented when the API is changed incompatibly, for
example when deprecated APIs are removed.

* minor -- will be incremented when the API is extended.  This covers cases
where a new API call is added. If a legacy API is replaced, the replacement will
have a different name and the legacy call shall remain available and marked as
deprecated.

* revision -- will be incremented for each bug fix release that does not alter
the API or its semantics.

