https://github.com/xellu/nautica-api/blob/main/nautica/services/sessions/__init__.py

The Session Service provides a simple session management system backed by `XelDB`.
It is designed to create, retrieve, and manage ephemeral or persistent sessions for objects such as users or API clients.

# Features
* Generate cryptographically random, hashed session IDs
* Associate sessions with reference IDs (e.g., user IDs)
* Optional expiration timestamps per session
* Single-process design (not distributed)
* Lazy cleanup of expired sessions
* Manual or programmatic deletion of sessions

# Usage
## Creating a Session
```py
from nautica.api import Sessions

sessionId = Sessions.create(refId="user_123", expire=3600)
```
* `refId` (str): Reference identifier for the session (commonly a user ID).
* `expire` (int | None): Lifetime in seconds. If None, the session never expires.

Returns the generated session ID (hashed string).

## Retrieving a Session
```py
refId = Sessions.get(session_id)
```
* Returns the associated reference ID if the session is valid.
* Returns `None` if the session has expired or does not exist.
* Expired sessions are automatically removed upon retrieval.

## Deleting Sessions
### Delete a single session
```py
Sessions.delete(session_id)
```

### Delete all sessions for a refID
```py
Sessions.delete_all("user_123")
```

### Delete all sessions except certain ones
```py
Sessions.delete_all_except("user_123", except_ids=[session_id])
```

### Delete Expired Sessions
```py
Sessions.delete_expired()
```
* Removes all expired sessions from the database.
* Must be called manually or scheduled externally (e.g., via a background task). Called on service init.

# Notes
* The service is **single-process only**, multiple processes should not access the same session database concurrently.
* Expired sessions are **removed lazily** on retrieval or via `delete_expired`.
* Session IDs are hashed, randomized, and should be treated as opaque identifiers.