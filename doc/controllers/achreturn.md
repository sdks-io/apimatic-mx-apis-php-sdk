# Achreturn

```php
$achreturnApi = $client->getAchreturnApi();
```

## Class Name

`AchreturnApi`

## Methods

* [Read ACH Retrun](../../doc/controllers/achreturn.md#read-ach-retrun)
* [List ACH Retruns](../../doc/controllers/achreturn.md#list-ach-retruns)
* [Create ACH Return](../../doc/controllers/achreturn.md#create-ach-return)


# Read ACH Retrun

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::
Use this endpoint to get an ACH return by its `guid` or `id`.

```php
function readAchRetrun(string $achReturnGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `achReturnGuid` | `string` | Template, Required | The unique identifier (`guid`) for the ACH return. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AchReturnResponseBody`](../../doc/models/ach-return-response-body.md).

## Example Usage

```php
$achReturnGuid = 'ach_return_guid2';

$achReturnApi = $client->getAchReturnApi();
$apiResponse = $achReturnApi->readAchRetrun($achReturnGuid);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AchReturnResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List ACH Retruns

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::
Use this endpoint to get all ACH returns.

```php
function listAchRetruns(
    ?string $institutionGuid = null,
    ?string $returnedAt = null,
    ?string $resolvedStatusAt = null,
    ?string $returnCode = null,
    ?string $returnStatus = null,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `institutionGuid` | `?string` | Query, Optional | The identifier for the institution associated with the ACH return. Defined by MX. |
| `returnedAt` | `?string` | Query, Optional | The date and time when the return was reported by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp. |
| `resolvedStatusAt` | `?string` | Query, Optional | The date and time when the return was resolved by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp |
| `returnCode` | `?string` | Query, Optional | The associated ACH return code and notice of change code. See [Return Codes](/api-reference/platform-api/reference/ach-return-fields/#return-codes) for a complete list. |
| `returnStatus` | `?string` | Query, Optional | The status of the return. See [Return Statuses](/api-reference/platform-api/reference/ach-return-fields/#return-status) for a complete list. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AchReturnsResponseBody`](../../doc/models/ach-returns-response-body.md).

## Example Usage

```php
$returnedAt = '02/13/2025 18:09:00';

$resolvedStatusAt = '02/13/2025 18:09:00';

$returnStatus = 'SUBMITTED';

$page = 1;

$recordsPerPage = 10;

$achReturnApi = $client->getAchReturnApi();
$apiResponse = $achReturnApi->listAchRetruns(
    null,
    $returnedAt,
    $resolvedStatusAt,
    null,
    $returnStatus,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AchReturnsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create ACH Return

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::

Use this endpoint to create an ACH return in our system.

```php
function createAchReturn(AchReturnCreateRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AchReturnCreateRequestBody`](../../doc/models/ach-return-create-request-body.md) | Body, Required | ACH return object to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AchReturnResponseBody`](../../doc/models/ach-return-response-body.md).

## Example Usage

```php
$body = AchReturnCreateRequestBodyBuilder::init()->build();

$achReturnApi = $client->getAchReturnApi();
$apiResponse = $achReturnApi->createAchReturn($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AchReturnResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

