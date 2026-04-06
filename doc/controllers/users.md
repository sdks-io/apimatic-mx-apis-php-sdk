# Users

Users represent an end user using the Platform API through your web or mobile app.

Users are created by MX clients and belong to a specific [client](docs.mx.com/products/connectivity/overview/data-architecture/#clients) on the platform.

```php
$usersApi = $client->getUsersApi();
```

## Class Name

`UsersApi`

## Methods

* [List Users](../../doc/controllers/users.md#list-users)
* [Create User](../../doc/controllers/users.md#create-user)
* [Delete User](../../doc/controllers/users.md#delete-user)
* [Read User](../../doc/controllers/users.md#read-user)
* [Update User](../../doc/controllers/users.md#update-user)


# List Users

Use this endpoint to list every user you've created in the MX Platform API.

```php
function listUsers(
    string $acceptVersion,
    ?int $page = null,
    ?int $recordsPerPage = null,
    ?string $id = null,
    ?string $email = null,
    ?bool $isDisabled = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `id` | `?string` | Query, Optional | The user `id` to search for. |
| `email` | `?string` | Query, Optional | The user `email` to search for. |
| `isDisabled` | `?bool` | Query, Optional | Search for users that are diabled. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UsersResponseBody`](../../doc/models/users-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$page = 1;

$recordsPerPage = 10;

$id = 'u-12324-abdc';

$email = 'example@example.com';

$isDisabled = true;

$usersApi = $client->getUsersApi();
$apiResponse = $usersApi->listUsers(
    $acceptVersion,
    $page,
    $recordsPerPage,
    $id,
    $email,
    $isDisabled
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UsersResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create User

Use this endpoint to create a new user. The API will respond with the newly-created user object if successful, containing a `guid` that you'll set as the `user_guid` in other requests when required. Disabling a user means that accounts and transactions associated with it will not be updated in the background by MX. It will also restrict access to that user’s data until they are no longer disabled.

```php
function createUser(string $acceptVersion, UserCreateRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`UserCreateRequestBody`](../../doc/models/user-create-request-body.md) | Body, Required | User object to be created. (None of these parameters are required, but the user object cannot be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$body = UserCreateRequestBodyBuilder::init()->build();

$usersApi = $client->getUsersApi();
$apiResponse = $usersApi->createUser(
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UserResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete User

Use this endpoint to delete the specified `user`. The response will have a status of `204 No Content` without an object.

:::warning
Deleting a user is permanent. Deleted users can never be restored. For more info, see [Deleting Objects](/api-reference/platform-api/overview/deleting-objects).
:::

```php
function deleteUser(string $acceptVersion, string $accept, string $userIdentifier): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$accept = 'application/json';

$userIdentifier = 'user_identifier6';

$usersApi = $client->getUsersApi();
$apiResponse = $usersApi->deleteUser(
    $acceptVersion,
    $accept,
    $userIdentifier
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read User

Use this endpoint to read the attributes of a specific user.

```php
function readUser(string $acceptVersion, string $userIdentifier): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$usersApi = $client->getUsersApi();
$apiResponse = $usersApi->readUser(
    $acceptVersion,
    $userIdentifier
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UserResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update User

Use this endpoint to update the attributes of the specified user.

```php
function updateUser(string $acceptVersion, string $userIdentifier, UserUpdateRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`UserUpdateRequestBody`](../../doc/models/user-update-request-body.md) | Body, Required | User object to be updated (None of these parameters are required, but the user object cannot be empty.) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$body = UserUpdateRequestBodyBuilder::init()->build();

$usersApi = $client->getUsersApi();
$apiResponse = $usersApi->updateUser(
    $acceptVersion,
    $userIdentifier,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UserResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

