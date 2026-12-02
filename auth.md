## Authorization

This document contains all routes and methods in relation to authentication.

### Register

- Request Type: `HTTP POST`
- Endpoint: `/api/auth/register`

> Request Example
```json
{
    "display_name": "timbo",
    "full_name": "Timbo Jones"
}
```

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Registration Successful",
    "data": {
        "key": "...",
        "jwt_token": "...",
        "expires": "2027-01-01T19:41:29.000Z"
    }
}
```
</details>

### Sign In

- Request Type: `HTTP POST`
- Endpoint: `/api/auth/signin`

> Request Example
```json
{
    "display_name": "peter",
    "key": "apple pie dinner"
}
```

<details>
<summary>View Response Example</summary>

```json
{
    "error": false,
    "message": "Sign in successful!",
    "data": {
        "jwt_token": "eyJhbGciOiJIUzI1NiIsI...",
        "expires": "2027-01-01T19:43:29.000Z"
    }
}
```
</details>