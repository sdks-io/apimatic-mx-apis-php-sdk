# Manageddata Deprecated

```php
$manageddataDeprecatedApi = $client->getManageddataDeprecatedApi();
```

## Class Name

`ManageddataDeprecatedApi`

## Methods

* [List Managed Institutions](../../doc/controllers/manageddata-deprecated.md#list-managed-institutions)
* [List Managed Members](../../doc/controllers/manageddata-deprecated.md#list-managed-members)
* [Create Managed Member](../../doc/controllers/manageddata-deprecated.md#create-managed-member)
* [Delete Managed Member](../../doc/controllers/manageddata-deprecated.md#delete-managed-member)
* [Read Managed Member](../../doc/controllers/manageddata-deprecated.md#read-managed-member)
* [Update Managed Member](../../doc/controllers/manageddata-deprecated.md#update-managed-member)
* [List Managed Accounts](../../doc/controllers/manageddata-deprecated.md#list-managed-accounts)
* [Create Managed Account](../../doc/controllers/manageddata-deprecated.md#create-managed-account)
* [Delete Managed Account](../../doc/controllers/manageddata-deprecated.md#delete-managed-account)
* [Read Managed Account](../../doc/controllers/manageddata-deprecated.md#read-managed-account)
* [Update Managed Account](../../doc/controllers/manageddata-deprecated.md#update-managed-account)
* [List Managed Transactions](../../doc/controllers/manageddata-deprecated.md#list-managed-transactions)
* [Create Managed Transaction](../../doc/controllers/manageddata-deprecated.md#create-managed-transaction)
* [Delete Managed Transaction](../../doc/controllers/manageddata-deprecated.md#delete-managed-transaction)
* [Read Managed Transaction](../../doc/controllers/manageddata-deprecated.md#read-managed-transaction)
* [Update Managed Transaction](../../doc/controllers/manageddata-deprecated.md#update-managed-transaction)


# List Managed Institutions

**This endpoint is deprecated.**

This endpoint returns a list of institutions which can be used to create partner-managed members.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration)
:::

```php
function listManagedInstitutions(
    string $acceptVersion,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$page = 1;

$recordsPerPage = 10;

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->listManagedInstitutions(
    $acceptVersion,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InstitutionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Managed Members

**This endpoint is deprecated.**

This endpoint returns a list of all the partner-managed members associated with the specified `user`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function listManagedMembers(
    string $acceptVersion,
    string $userGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MembersResponseBody`](../../doc/models/members-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->listManagedMembers(
    $acceptVersion,
    $userGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MembersResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Managed Member

**This endpoint is deprecated.**

Use this endpoint to create a new partner-managed `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function createManagedMember(
    string $acceptVersion,
    string $userGuid,
    ManagedMemberCreateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedMemberCreateRequestBody`](../../doc/models/managed-member-create-request-body.md) | Body, Required | Managed member to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = ManagedMemberCreateRequestBodyBuilder::init()->build();

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->createManagedMember(
    $acceptVersion,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MemberResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Managed Member

**This endpoint is deprecated.**

Use this endpoint to delete the specified partner-managed `member`. The endpoint will respond with a status of `204 No Content` without a resource.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function deleteManagedMember(
    string $acceptVersion,
    string $memberGuid,
    string $accept,
    string $userGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$accept = 'application/json';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->deleteManagedMember(
    $acceptVersion,
    $memberGuid,
    $accept,
    $userGuid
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


# Read Managed Member

**This endpoint is deprecated.**

This endpoint returns the attributes of the specified partner-managed`member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function readManagedMember(string $acceptVersion, string $memberGuid, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->readManagedMember(
    $acceptVersion,
    $memberGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MemberResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Managed Member

**This endpoint is deprecated.**

Use this endpoint to update the attributes of the specified partner_managed `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function updateManagedMember(
    string $acceptVersion,
    string $memberGuid,
    string $userGuid,
    ManagedMemberUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedMemberUpdateRequestBody`](../../doc/models/managed-member-update-request-body.md) | Body, Required | Managed member object to be updated (While no single parameter is required, the request body can't be empty).<br><br>:::warning Deprecated<br>This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).<br>::: |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = ManagedMemberUpdateRequestBodyBuilder::init()->build();

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->updateManagedMember(
    $acceptVersion,
    $memberGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MemberResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Managed Accounts

**This endpoint is deprecated.**

Use this endpoint to retrieve a list of all the partner-managed accounts associated with the given partner-managed member.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function listManagedAccounts(
    string $acceptVersion,
    string $memberGuid,
    string $userGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AccountsResponseBody`](../../doc/models/accounts-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->listManagedAccounts(
    $acceptVersion,
    $memberGuid,
    $userGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AccountsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Managed Account

**This endpoint is deprecated.**

Use this endpoint to create a partner-managed account.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function createManagedAccount(
    string $acceptVersion,
    string $memberGuid,
    string $userGuid,
    ManagedAccountCreateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedAccountCreateRequestBody`](../../doc/models/managed-account-create-request-body.md) | Body, Required | Managed account to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = ManagedAccountCreateRequestBodyBuilder::init()->build();

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->createManagedAccount(
    $acceptVersion,
    $memberGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AccountResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Managed Account

**This endpoint is deprecated.**

Use this endpoint to delete a partner-managed account according to its unique GUID. If successful, the API will respond with a status of `204 No Content`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function deleteManagedAccount(
    string $acceptVersion,
    string $accountGuid,
    string $memberGuid,
    string $userGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->deleteManagedAccount(
    $acceptVersion,
    $accountGuid,
    $memberGuid,
    $userGuid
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


# Read Managed Account

**This endpoint is deprecated.**

Use this endpoint to read the attributes of a partner-managed account according to its unique guid.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function readManagedAccount(
    string $acceptVersion,
    string $accountGuid,
    string $memberGuid,
    string $userGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->readManagedAccount(
    $acceptVersion,
    $accountGuid,
    $memberGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AccountResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Managed Account

**This endpoint is deprecated.**

Use this endpoint to update the attributes of a partner-managed account according to its unique GUID.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function updateManagedAccount(
    string $acceptVersion,
    string $accountGuid,
    string $memberGuid,
    string $userGuid,
    ManagedAccountUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedAccountUpdateRequestBody`](../../doc/models/managed-account-update-request-body.md) | Body, Required | Managed account object to be updated (While no single parameter is required, the request body can't be empty). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = ManagedAccountUpdateRequestBodyBuilder::init()->build();

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->updateManagedAccount(
    $acceptVersion,
    $accountGuid,
    $memberGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AccountResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Managed Transactions

**This endpoint is deprecated.**

This endpoint returns a list of all the partner-managed transactions associated with the specified `account`, scoped through a `user` and a `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function listManagedTransactions(
    string $acceptVersion,
    string $accountGuid,
    string $memberGuid,
    string $userGuid,
    ?int $page = null,
    ?string $fromDate = null,
    ?string $toDate = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `fromDate` | `?string` | Query, Optional | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `?string` | Query, Optional | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBody`](../../doc/models/transactions-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$fromDate = '2024-02-01';

$toDate = '2024-08-28';

$recordsPerPage = 10;

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->listManagedTransactions(
    $acceptVersion,
    $accountGuid,
    $memberGuid,
    $userGuid,
    $page,
    $fromDate,
    $toDate,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to create a new partner-managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function createManagedTransaction(
    string $acceptVersion,
    string $accountGuid,
    string $memberGuid,
    string $userGuid,
    ManagedTransactionCreateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedTransactionCreateRequestBody`](../../doc/models/managed-transaction-create-request-body.md) | Body, Required | Managed transaction to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = ManagedTransactionCreateRequestBodyBuilder::init()->build();

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->createManagedTransaction(
    $acceptVersion,
    $accountGuid,
    $memberGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to delete the specified partner-managed `transaction`. The endpoint will respond with a status of `204 No Content` without a resource.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function deleteManagedTransaction(
    string $acceptVersion,
    string $accountGuid,
    string $memberGuid,
    string $transactionGuid,
    string $userGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->deleteManagedTransaction(
    $acceptVersion,
    $accountGuid,
    $memberGuid,
    $transactionGuid,
    $userGuid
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


# Read Managed Transaction

**This endpoint is deprecated.**

Requests to this endpoint will return the attributes of the specified partner-managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function readManagedTransaction(
    string $acceptVersion,
    string $accountGuid,
    string $memberGuid,
    string $transactionGuid,
    string $userGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->readManagedTransaction(
    $acceptVersion,
    $accountGuid,
    $memberGuid,
    $transactionGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to update the attributes of the specified partner_managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```php
function updateManagedTransaction(
    string $acceptVersion,
    string $accountGuid,
    string $memberGuid,
    string $transactionGuid,
    string $userGuid,
    ManagedTransactionUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedTransactionUpdateRequestBody`](../../doc/models/managed-transaction-update-request-body.md) | Body, Required | Managed transaction object to be updated (While no single parameter is required, the request body can't be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = ManagedTransactionUpdateRequestBodyBuilder::init()->build();

$managedDataDeprecatedApi = $client->getManagedDataDeprecatedApi();
$apiResponse = $managedDataDeprecatedApi->updateManagedTransaction(
    $acceptVersion,
    $accountGuid,
    $memberGuid,
    $transactionGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

