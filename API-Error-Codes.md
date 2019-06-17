Error Code | Error | Additional Properties | Description
--|--|--|--
1001 | InvalidTokenError | headers.set-cookie[ACCESS_TOKEN] <br> (cleared and expired) | Invalid token: Token could not be decoded. Token will be invalidated.
1002 | AccountNotFoundError | | Invalid account: Account with specified identifier does not exist.
1003 | InvalidUsernameOrPasswordError | | Invalid login details: Username not found or password is incorrect.
1004 | InvalidParametersError | body.invalid_params: list[{<br> &nbsp; name,<br>&nbsp; reason<br> }]| Input violates certain conditions. Fields found in invalid_params.
1005 | UserNotFoundError || User given search params was not found.
1006 | UnauthorizedError || Not authorized to perform this request.
1007 | DatabaseError || There was a problem with this request on the database.
1008 | NoTokenError || Expected a token but was not found.
1009 | ResourceNotFoundError || Resource with given search terms not found on the database.