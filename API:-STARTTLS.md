# STARTTLS API Semantics

Currently when `select_starttls()` is called (when processing the SMTP EHLO verb,
an SSL_CTX is automatically created if one was not provided by the application using
`smtp_starttls_set_ctx()`. There is no way to explicitly request this not happen,
for example, by calling smtp_starttls_set_ctx (session, NULL).
Therefore the semantics of the STARTTLS API should be reviewed.

Possibly along the following lines:
* create the SSL_CTX automatically unless smtp_starttls_set_ctx(session, NULL) is called explicitly.
* if smtp_starttls_set_ctx(session, NULL) is called, fail smtp_starttls_enable() for values other than `Starttls_DISABLED`.

This should disrupt existing applications least - most, presumably, never call `smtp_starttls_set_ctx()`.

However, the above behaviour may not be the most intuitive.
An alternative option is:
* remove automatic creation entirely.
* add a `smtp_starttls_default_ctx()` API to create a SSL_CTX.
* require an application to either call `smtp_starttls_set_ctx()` or `smtp_starttls_default_ctx()` to enable STARTTLS support.
* unless enabled, fail smtp_starttls_enable() for values other than `Starttls_DISABLED`.

## Other issues

As OpenSSL evolves in terms of TLS version support, older libESMTP will possibly drift away from the reccommended minimum TLS version.
Applications have always been able to use OpenSSL to create an SSL_CTX explicitly and tell libESMTP to use it.  Make this advice explicit.

There is no value to call smtp_starttls_set_ctx() more than once for a session.  Fail the API on second and subsequent attempts.