Welcome to the CiviCRM Blocks wiki!

# Output buffering

I was getting inconsistent submissions with the "Could not find valid value for id" error and this warning in the log:

> Warning: session_start(): Cannot start session when headers already sent in backdrop_session_start() (line 285 of /path/core/includes/session.inc).

In one of the rabbit holes I went down somebody suggested setting a value for output buffering in the PHP ini file.

`output_buffering = 8192` seems to be doing the trick.