## Userdata

The libESMTP application API is too difficult to use;
ie the `smtp_xxx_application_data()` calls.

This API allows applications to attach
custom data to the libESMTP structures. Unfortunately when a `smtp_session_t` is destroyed
any pointers to application data are quietly discarded.  This is a significant potential for memory leaks.

In the absence of another garbage collection method in the application
this can only  be avoided by explicitly enumerating the hierarchy of libESMTP
structures and explicitly calling free() or dereferencing the application data before destroying
the session. Code to do this must be provided in the application; every application is
forced to provide this code.

It is proposed to deprecate these APIs and provide replacements which allow a destructor
function to be provided.