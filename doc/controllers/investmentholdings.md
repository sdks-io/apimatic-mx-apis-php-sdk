# Investmentholdings

```php
$investmentholdingsApi = $client->getInvestmentholdingsApi();
```

## Class Name

`InvestmentholdingsApi`

## Methods

* [List Holdings by Member](../../doc/controllers/investmentholdings.md#list-holdings-by-member)
* [List Holdings](../../doc/controllers/investmentholdings.md#list-holdings)
* [Read Holding](../../doc/controllers/investmentholdings.md#read-holding)
* [List Holdings by Account](../../doc/controllers/investmentholdings.md#list-holdings-by-account)
* [Deactivate User](../../doc/controllers/investmentholdings.md#deactivate-user)


# List Holdings by Member

This endpoint lists all holdings associated with the specified member.

```php
function listHoldingsByMember(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvestmentHoldingsResponseBody`](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$investmentHoldingsApi = $client->getInvestmentHoldingsApi();
$apiResponse = $investmentHoldingsApi->listHoldingsByMember(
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
    echo 'InvestmentHoldingsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Holdings

This endpoint lists all holdings associated with the user across all accounts.

```php
function listHoldings(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvestmentHoldingsResponseBody`](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$investmentHoldingsApi = $client->getInvestmentHoldingsApi();
$apiResponse = $investmentHoldingsApi->listHoldings(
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
    echo 'InvestmentHoldingsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Holding

Use this endpoint to read the attributes of a specific `holding`.

```php
function readHolding(string $acceptVersion, string $holdingGuid, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `holdingGuid` | `string` | Template, Required | The unique id for a `holding`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvestmentHoldingResponseBody`](../../doc/models/investment-holding-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$holdingGuid = 'HOL-d65683e8-9eab-26bb-bcfd-ced159c9abe2';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$investmentHoldingsApi = $client->getInvestmentHoldingsApi();
$apiResponse = $investmentHoldingsApi->readHolding(
    $acceptVersion,
    $holdingGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InvestmentHoldingResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Holdings by Account

This endpoint lists all holdings associated with the particular account defined.

```php
function listHoldingsByAccount(
    string $acceptVersion,
    string $accountGuid,
    string $userGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvestmentHoldingsResponseBody`](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$investmentHoldingsApi = $client->getInvestmentHoldingsApi();
$apiResponse = $investmentHoldingsApi->listHoldingsByAccount(
    $acceptVersion,
    $accountGuid,
    $userGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InvestmentHoldingsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Deactivate User

This endpoint deactivates the specific user from the `/investment_holdings` product. To reactivate a user, use any of the current `/investment_holding` endpoints.

```php
function deactivateUser(string $acceptVersion, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InvestmentHoldingsDeactivation`](../../doc/models/investment-holdings-deactivation.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$investmentHoldingsApi = $client->getInvestmentHoldingsApi();
$apiResponse = $investmentHoldingsApi->deactivateUser(
    $acceptVersion,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InvestmentHoldingsDeactivation:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

