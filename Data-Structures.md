User data structure in JSON format:
```json
    {
        "account": Number, // account number a user is associated with
        "name": String, // user name
        "password": String, // user password
        "key": String, // optional public key used for authentication
        "roles": [String, ...], // user roles
        "permissions": [ // list of permissions
            {
                "resource": String, // REST resource (optional, if missing then all resources are subject of action)
                "methods": [String, ...], // HTTP methods (optional, if missing then all methods are subject of action)
                "action": "allow" | "deny" // action applied to subject
            },
            ...
        ]
    }
```
