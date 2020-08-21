[![](https://imgs.xkcd.com/comics/dependency.png)](https://xkcd.com/2347/)

I don't think libESMTP occupies that niche
but I relate to the guy from Nebraska.

# Call to libESMTP Package Maintainers

libESMTP has always suffered from a lack of stable hosting and issue tracking. Hopefully
that is now resolved by hosting and maintaining on GitHub.

Without a centralised location for bug-fixes or updates for CVE's or tracking updates
to dependencies, tarballs downloaded from the now defunct web-sites have become widely
dispersed and suffer from a lack of maintenance.

libESMTP v1.0.6 is nearly a decade old and is gradually drifting out of step with current
platforms and dependencies, in particular OpenSSL.

This is therefore a call to package maintainers or users who have modified libESMTP
to submit those changes to be consolidated as part of the official libESMTP release
where appropriate. The aim is to provide a consistent, high quality, modern release
across all platforms.

## Submit Patches

Changes may be submitted by raising an issue with explanatory text and either including diffs
(patch format) against the libesmtp-1.0.6 tarball originally downloaded from stafford.uklinux.net
or brianstafford.info against the libesmtp-1.0.6 branch in the repository, or as a pull request.

Thanks in advance!