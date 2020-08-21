libESMTP's auth-client module currently provides the following SMTP AUTH mechanisms:
* CRAM-MD5
* LOGIN
* PLAIN
* NTLM
* EXTERNAL

Apart from EXTERNAL which is intended to indicate that authentication has occurred "out-of-band"
none of these mechanisms comply with contemporary requirements.  LOGIN and NTLM are non-standard
and PLAIN can only be used when the underlying transport is encrypted.

The options are to migrate to a third party library to handle authentication and deprecate libESMTP's auth-client module
or to modernise auth-client. I had attempted to do this about 10 years ago to migrate to gsasl with v1.0.7rc1 but never had feedback.

The downside of migrating to a 3rd party library is that the API will change making a drop-in replacement impossible.
However modernising auth-client may have the same effect as the nature and semantics of authentication tokens required for more modern
AUTH mechanisms would force API changes to be usable.