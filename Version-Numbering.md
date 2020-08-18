# Bug Fix

The `libesmtp-1.0.6` branch will be used to maintain bug-fixes to the last major
release of libESMTP as found in the tarballs from the original (now defunct) web-site.

There was a 1.0.7rc1 release candidate which was intended to migrate libESMTP to
using gsasl as an alternative to the native auth-client code. No feedback was ever
received on this an no further development occurred.

Therefore to avoid confusion regarding version numbers bug-fix releases
(including OpenSSL issues) will be maintained on the `libesmtp-1.0.6` branch
and tagged as v1.0.6.n

# New Features

libESMTP will migrate to a contemporary version numbering system. Odd numbered
releases will represent unstable (development) releases and even versions
for stable releases.

For example the next feature development cycle will be numbered as version 1.1.x.
When this is considered stable the version number will be set to v1.2 and
further development will occur on v1.3. Bug fixes to the stable release will be numbered
v1.2.x.
