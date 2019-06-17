# API Documentation

## Implementation guidelines
API requests are processed via the following structure.
1. User makes API request
1. Router makes controller calls based on route and request type
1. Controller makes appropriate model calls
1. Model returns to controller
1. Controller generates http response based on model return and passes it to user

## API Requests
### /accounts
#### POST /accounts
Creates an account in the accounts table and a corresponding user in the users table.

```
request: {
    body: {
        username,
        email,
        password
    }
}
```

```
response: {
    body: {
        user
    }
}
```

Failure type | Error response code
--|--
Schema validation error | 1004

### /auth
#### POST /auth/token
Sends back a set-cookie header containing auth token

```
request: {
    body: {
        username,
        password
    }
}
```

```
response: {
    headers: {
        set-cookie: ACCESS_TOKEN
    },
    body: {
        user
    }
}
```
Failure type | Error response code
--|--
Account not found | 1003
Password doesn't match | 1003
Associated user not found | 1005

#### DELETE /auth/cookie
Sends back a set-cookie header to clear access token

```
request: {}
```

```
response: {
    headers: {
        set-cookie: expired empty ACCESS_TOKEN
    }
}
```

#### GET /auth/me
Sends back user based on access token cookie

```
request: {
    headers: {
        cookie: <optional> ACCESS_TOKEN
    }
}
```
No token:
```
response: {}
```
Token:
```
response: {
    body: {
        user
    }
}
```

Failure type | Error response code 
--|--
Bad token | 1001
User with decoded username not found | 1001

### /user
#### GET /user/exercise-logs
Gets user's exercise logs
```
request: {
    headers: {
        cookie: ACCESS_TOKEN
    }
}
```

```
response: {
    body: {
        exerciseLogs
    }
}
```

Failure type | Error response code
--|--
User with decoded username not found | 1001
No token found | 1008
Bad token | 1001

#### POST /user/exercise-logs
Creates a user's exercise log
```
request: {
    headers: {
        cookie: ACCESS_TOKEN
    }
    body: {
        date,
        exerciseName,
        type,
        progress
    }
}
```

```
response: {
    body: {
        exerciseLog
    }
}
```

Failure type | Error response code
--|--
User with decoded username not found | 1001 
No token found | 1008
Bad token | 1001 
Schema validation error | 1004
Schema database error | 1007

#### DELETE /user/exercise-logs/:id
Deletes a user's exercise log
```
request: {
    headers: {
        cookie: ACCESS_TOKEN
    }
}
```

```
response: {}
```

Failure type | Error response code
--|--
User with decoded username not found | 1001 
No token found | 1008
Bad token | 1001 
Exercise Log not found with given id | 1009
User extracted from cookie is not the owner of the exercise log | 1006