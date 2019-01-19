We use environmental variables to store certain environments, secrets, and keys. These can be set in a [multitude of ways](#environmental-variable-setting) in the form of `NAME=VALUE`.

## Table of Contents

* [Variables](#variables)
* [Environmental Variable Setting](#environmental-variable-setting)

## Variables

These are the variables that can be set for the application.

For complete application functionality, `S3_SECRET_KEY`, `S3_KEY`, and `S3_REGION` must be implemented.

### General Variables

Variable | Value | Description
--|--|--
NODE_ENV | `dev`\|`test`\|`prod`<br> default=`dev` | Chooses the environment to run in. See below for config defaults for each of the environments.
APP_PORT | int | Chooses the port to run the backend on.
DB_HOST | string | Provides the host url of the database.
DB_PORT | string | Provides the port of the database.
DB_NAME | string | Provides the name of the database.
AUTH_SECRET | string | Chooses the key used to verify JWT tokens.
S3_SECRET_KEY | string | Provides the secret access key for the S3 database. Required for photos.
S3_KEY | string | Provides the access key id for the S3 database. Required for photos.
S3_REGION | string | Provides the region for the S3 database. Required for photos.

### Development environment
These variables are only used when `NODE_ENV=dev`. They will be overwritten by any of the general variables set above.

Variable | Value | Description
--|--|--
DEV_APP_PORT | int<br> default=`8080`| Chooses the port to run the backend on.
DEV_DB_HOST | string<br> default=`localhost`| Provides the host url of the database.
DEV_DB_PORT | string<br> default=`27017` | Provides the port of the database.
DEV_DB_NAME | string<br> default=`gymmate` | Provides the name of the database.
DEV_AUTH_SECRET | string<br> default=`dev server secret` | Chooses the key used to verify JWT tokens.

### Testing environment
These variables are only used when `NODE_ENV=test`. They will be overwritten by any of the general variables set above.

Variable | Value | Description
--|--|--
TEST_APP_PORT | int<br> default=`8080`| Chooses the port to run the backend on.
TEST_DB_HOST | string<br> default=`localhost`| Provides the host url of the database.
TEST_DB_PORT | string<br> default=`27017` | Provides the port of the database.
TEST_DB_NAME | string<br> default=`testGymmate` | Provides the name of the database.
TEST_AUTH_SECRET | string<br> default=`test server secret` | Chooses the key used to verify JWT tokens. 

### Production environment
These variables are only used when `NODE_ENV=prod`. They will be overwritten by any of the general variables set above.

Variable | Value | Description
--|--|--
PROD_APP_PORT | int<br> | Chooses the port to run the backend on.
PROD_DB_HOST | string<br> | Provides the host url of the database.
PROD_DB_PORT | string<br> | Provides the port of the database.
PROD_DB_NAME | string<br> | Provides the name of the database.
PROD_AUTH_SECRET | string<br> | Chooses the key used to verify JWT tokens.


## Environmental Variable Setting
There are a few ways to set environmental variables. 
* [Dotenv](#dotenv)
* [Export/Set](#exportset)
* [Inline set](#inline-set)

### Dotenv
This is the recommended form of setting environmental variables for the app. They can be set in `fitzpo/root/backend/.env` in the form of `NAME=VALUE` with each separated by a new line. E.g.:


    NODE_ENV=test
    TEST_DB_NAME=testdb
    TEST_APP_PORT=8080
    PROD_AUTH_SECRET=super secret auth secret

### Export/Set

You can use global environmental variables for the app. `export NAME=VALUE` in Unix based shells, or as `SET NAME=VALUE` in Windows CMD.

### Inline set

You can prepend the server run command with `NAME=VALUE` to set the environmental variable for that instance. E.g. `NODE_ENV=test npm start` to run the server with the testing environment.