# Verifiablecredentials

```php
$verifiablecredentialsApi = $client->getVerifiablecredentialsApi();
```

## Class Name

`VerifiablecredentialsApi`

## Methods

* [Get Identity Data](../../doc/controllers/verifiablecredentials.md#get-identity-data)
* [Get Accounts Data](../../doc/controllers/verifiablecredentials.md#get-accounts-data)
* [Get Transactions Data](../../doc/controllers/verifiablecredentials.md#get-transactions-data)


# Get Identity Data

Get an MX-issued verifiable credential of a user's identity data.

```php
function getIdentityData(string $acceptVersion, string $userGuid, string $memberGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$verifiableCredentialsApi = $client->getVerifiableCredentialsApi();
$apiResponse = $verifiableCredentialsApi->getIdentityData(
    $acceptVersion,
    $userGuid,
    $memberGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'VcResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Accounts Data

Get an MX-issued verifiable credential of a user's accounts data.

```php
function getAccountsData(string $acceptVersion, string $userGuid, string $memberGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$verifiableCredentialsApi = $client->getVerifiableCredentialsApi();
$apiResponse = $verifiableCredentialsApi->getAccountsData(
    $acceptVersion,
    $userGuid,
    $memberGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'VcResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Transactions Data

Get an MX-issued verifiable credential of a user's transaction data.

```php
function getTransactionsData(
    string $acceptVersion,
    string $userGuid,
    string $accountGuid,
    ?string $startTime = null,
    ?string $endTime = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `startTime` | `?string` | Query, Optional | Filter transactions from this date. Must be in the format YYYY-MM-DD. The range is limited to 1 year. |
| `endTime` | `?string` | Query, Optional | Filter transactions to this date. Must be in the format YYYY-MM-DD. The range is limited to 1 year. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$startTime = '2015-09-20';

$endTime = '2015-09-20';

$verifiableCredentialsApi = $client->getVerifiableCredentialsApi();
$apiResponse = $verifiableCredentialsApi->getTransactionsData(
    $acceptVersion,
    $userGuid,
    $accountGuid,
    $startTime,
    $endTime
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'VcResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

