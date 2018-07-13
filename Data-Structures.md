# User data structure in JSON format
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
# JWT token request in JSON format
```
{
    "claim": {
        "user": String, // user name
        "password": String, // user password
        "subjects": [ // subjects an access is requested to (optional, if missing then access is requested to all subjects)
            {
                "resources": [String, ...], // REST resources (optional, if missing then access is requested to all resources)
                "methods": [String, ...], // HTTP methods (optional, if missing then access is requested to all methods)
            },
            ...
        ]
    },
    "signature": String // optional claim signature used in case of authentication with asymmetric keys
}
```
# JWT token response in JSON format
```
{
    "token": String, // JWT token (optional, present only if authentication was successful)
    "error": String // error message (optional, present only if authentication was not successful)
}
```
## JWT token format
### Header
```
{
    "alg": String, // hashing algorithm used for token creation
    "typ": "JWT"
}
```
### Payload
```
{
    "acc": Number, // account number a user is associated with
    "sub": String, // user name
    "exp": Number, // expiration time of the token
    "iat": Number, // time when JWT was issued
    "jti": Number, // JWT unique identifier
    "prm": [...] // list of permissions
}
```