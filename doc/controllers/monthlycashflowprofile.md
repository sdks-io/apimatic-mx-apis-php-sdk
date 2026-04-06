# Monthlycashflowprofile

```php
$monthlycashflowprofileApi = $client->getMonthlycashflowprofileApi();
```

## Class Name

`MonthlycashflowprofileApi`

## Methods

* [Read Monthly Cash Flow Profile](../../doc/controllers/monthlycashflowprofile.md#read-monthly-cash-flow-profile)
* [Update Monthly Cash Flow Profile](../../doc/controllers/monthlycashflowprofile.md#update-monthly-cash-flow-profile)


# Read Monthly Cash Flow Profile

Read monthly cash flow profile.

```php
function readMonthlyCashFlowProfile(string $userIdentifier, string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MonthlyCashFlowResponseBody`](../../doc/models/monthly-cash-flow-response-body.md).

## Example Usage

```php
$userIdentifier = 'user_identifier6';

$acceptVersion = 'v20250224';

$monthlyCashFlowProfileApi = $client->getMonthlyCashFlowProfileApi();
$apiResponse = $monthlyCashFlowProfileApi->readMonthlyCashFlowProfile(
    $userIdentifier,
    $acceptVersion
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MonthlyCashFlowResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Monthly Cash Flow Profile

Use this endpoint to update the attributes of a `monthly_cash_flow_profile`.

```php
function updateMonthlyCashFlowProfile(
    string $userIdentifier,
    string $acceptVersion,
    MonthlyCashFlowProfileRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`MonthlyCashFlowProfileRequestBody`](../../doc/models/monthly-cash-flow-profile-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MonthlyCashFlowResponseBody`](../../doc/models/monthly-cash-flow-response-body.md).

## Example Usage

```php
$userIdentifier = 'user_identifier6';

$acceptVersion = 'v20250224';

$body = MonthlyCashFlowProfileRequestBodyBuilder::init()->build();

$monthlyCashFlowProfileApi = $client->getMonthlyCashFlowProfileApi();
$apiResponse = $monthlyCashFlowProfileApi->updateMonthlyCashFlowProfile(
    $userIdentifier,
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MonthlyCashFlowResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

