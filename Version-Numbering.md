# Version Numbering

libESMTP version numbering uses the pattern `major.minor.revision` where each
number is determined by the following policy.

* major -- incremented when the API is changed incompatibly, for
example when deprecated APIs are removed. Minor and revision are reset
to zero when incremented.

* minor -- incremented when the API is extended.  This covers cases
where a new API call is added. Revision is reset to zero when incremented.

* revision -- incremented for each bug fix release that does not alter
the API or its semantics.

## Legacy APIs

If a legacy API is replaced, the replacement will have a different name.
The legacy call shall remain available in libESMTP for backward compatibility. 
Legacy declarations are not available by default; to use them
`LIBESMTP_ENABLE_DEPRECATED_SYMBOLS` must be defined before including `libesmtp.h`.
However the declaration is flagged as deprecated, for example GCC or Clang will
issue a warning if used. This behaviour is intended to encourage developers to
upgrade their code.