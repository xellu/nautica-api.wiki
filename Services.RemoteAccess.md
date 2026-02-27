https://github.com/xellu/nautica-api/tree/main/nautica/services/remoteaccess

Remote Access is an **experimental** service, which provides an alternative way to access Nautica's Shell service, even with Systemd enabled. You can use the [Nautica Remote](https://github.com/xellu/nautica-remote) electron app to connect to it.

# Disclaimer
1. This is an experimental feature, may be subject to change at any moment.
2. This is an internal service, used for remote access to `services.shell` and log streaming over WebSockets, and should **NOT** be exposed, or a part of your API.

# Purpose
Remote Access service provides:
- Authentication over WebSockets
- Real-time log monitoring
- Remote command execution (through `services.shell`, not on system level)

It is intended to be used behind a VPN you control and only if can't access the console, or have `framework.systemd` enabled. If you have console access (for example if you're using `screen` on linux), it is recommended to not use this feature. Do NOT expose this (`/nautica:remote`) endpoint to the public.

# Configuration
```jsonc
//nautica.config.json

"services": {
    //...
    "remoteAccess": {
        "enabled": false, //Enables or disabled the service
        "accessKeys": ["your-secret-key"], //List of valid authentication keys
        
        "host": "127.0.0.1", //Bind address
        "port": 3711, //WebSocket Server port
     }
     //...
}
```

# Security Notes
- Authentication is key-based
- No rate-limiting
- No encryption beyond WebSocket transport
- Exposes direct access into `services.shell` and potential for RCE
NEVER expose this endpoint to public, preferably behind a proxy or a VPN

# Protocol Overview
The service listens on the port provided in `services.remoteAccess.port`, on the endpoint `/nautica:remote`
## Packet Types
ID      | Direction         | Description
--------|-------------------|-----
auth    | Client -> Server  | Authenticate using one of the keys defined in `services.remoteAccess.accessKeys`
command | Client -> Server  | Execute a shell command
log     | Server -> Client  | Log streaming

