User data structure in JSON format:
```
{
    "account": Number, // account number a user is associated with
    "name": String, // user name
    "password": String, // user password
    "key": String, // optional public key used for authentication
    "roles": [String, ...], // user roles
    "permissions": [ // list of permissions
        {
            "subjects": [ // subjects of action (optional, if missing then all resources and methods are subjects of action)
                {
                    "resources": [String, ...], // REST resources (optional, if missing then all resources are subjects of action)
                    "methods": [String, ...], // HTTP methods (optional, if missing then all methods are subjects of action)
                },
                ...
            ],
            "action": "allow" | "deny" // action applied to subjects
        },
        ...
    ]
}
```
