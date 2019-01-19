## Users

### Table of Contents

* [Attributes](#attributes)
* [Register a User](#register-a-user) (POST /users/)
* [Retrieve a User](#retrieve-a-user) (GET /users/:username)
* [Retrieve an Email](#retrieve-an-email) (GET /users/emails/:email)

### Attributes
Attribute | Type | Description
--|--|--
username | string<br> _required_<br> _unique_ | Display username and identifier for the user to interact with other users. Uniqueness is case-insensitive (e.g. userNAME and USERname are not unique), but preserves case.
email | string<br> _required_<br> _unique_ | Email used for last-resort verification and to contact users outside of website. Must be of valid email format.
password | string<br> _required_ | Password hash used for authentication, generated with bcrypt.

### Register a User

A user may be registered to the database.

Definition:
```
POST http://localhost:8080/users/
```

Example Request:
```
curl -X POST localhost:8080/users \
 -H "Content-Type: application/json" \
 -d '{
   "username":"coolusername", 
   "email":"mycoolemail@gmail.com", 
   "password":"mypassword!123"
     }'
```

Example Response:
```
{
  "username":"coolusername"
}
```

Arguments

Attribute | Type | Description
--|--|--
username | string<br> _required_ | Display username and identifier for the user to interact with other users. Must be not be already in use. Usernames are case-insensitive with each other as identifiers (e.g. userNAME and USERname are not unique), but preserve case.
email | string<br> _required_ | Email used for last-resort verification and to contact users outside of website. Must be of valid email format, and must not be in use.
password | string<br> _required_ | Password to be passed in so that it can be hashed and stored. Must include at least one special character ( !@#$%^&*? ), at least one number, and at least one letter. Must be 8 or more characters long.

### Retrieve a user

Retrieve a user's information. If valid auth token is supplied, retrieve both username and email. If not, retrieve the username.

Definition:
```
GET /users/:username
```

Example Request:
```
curl localhost:8080/users/coolusername
```

Example Response:
```
{
  "username":"coolusername"
}
```

Example 2 Request:
```
curl localhost:8080/users/othercoolusername \
 -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6InVzZXJuYW1lIiwiaWF0IjoxNTQ3ODY4MDcwLCJleHAiOjE1NDg0NzI4NzB9.ZtWb81C2CyMB6xQJC6uGxFN3P60864ZkjCwTukCU3DM"
```

Example 2 Response:
```
{
  "username":"othercoolusername",
  "email":"othercoolemail@gmail.com"
}
```

Arguments

Attribute | Type | Description
--|--|--
username | string<br> _required_ | The username of the desired user.

### Retrieve an email

Retrieve an email if in use. Return an empty response otherwise.

Definition:
```
GET /users/emails/:email
```

Example Request:
```
curl localhost:8080/users/emails/mycoolemail@gmail.com
```

Example Response:
```
{
  "email":"mycoolemail@gmail.com"
}
```

Arguments

Attribute | Type | Description
--|--|--
email | string<br> _required_ | The desired email to check.