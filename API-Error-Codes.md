Error Code | Error | Additional Properties | Description
--|--|--|--
1000 | UsernameOrEmailNotUniqueError | | Register user: Username and/or email are not unique.
1001 | InvalidTokenError | | Invalid token: Token could not be decoded. Token will be invalidated.
1002 | AccountNotFoundError | | Invalid account: Account with specified identifier does not exist.
1003 | InvalidUsernameOrPasswordError | | Invalid login details: Username not found or password is incorrect.
1004 | InvalidParametersError | invalid_params:  list[{ name, reason }]| Input violates certain conditions found in invalid_params
1005 | ParametersNotUniqueError | invalid_params:  list[{ name, reason }] | Input fields must be unique; values have already been taken, params in invalid_params
1006 | NullParametersError | invalid_params:  list[{ name, reason }] | Input fields must be defined and not null