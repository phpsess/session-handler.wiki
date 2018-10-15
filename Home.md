## What it does
- Encrypts the session data in such a way that even if you have access to the session files,
the source code AND the app-key, you wouldn't be able to decrypt it;
- Prevents session fixation: if a non-existent session-id is given, a new one is generated
instead of accepting arbitrary ids from the request;
- Implements session locking: if two requests try to manipulate the session at the same time,
one will have to wait for the session to be unlocked;
- Warn about insecure session ini settings.