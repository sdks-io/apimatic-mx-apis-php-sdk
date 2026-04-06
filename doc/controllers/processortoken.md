# Processortoken

```php
$processortokenApi = $client->getProcessortokenApi();
```

## Class Name

`ProcessortokenApi`

## Methods

* [Request Authorization Code](../../doc/controllers/processortoken.md#request-authorization-code)
* [List Tokens](../../doc/controllers/processortoken.md#list-tokens)
* [Request Account Number](../../doc/controllers/processortoken.md#request-account-number)
* [Check Real Time Account Balance](../../doc/controllers/processortoken.md#check-real-time-account-balance)
* [Read Account Balance](../../doc/controllers/processortoken.md#read-account-balance)
* [Get Account Owner Info](../../doc/controllers/processortoken.md#get-account-owner-info)


# Request Authorization Code

Clients use this endpoint to request an authorization code according to the parameters specified in the scope. Clients then pass this code to processors. Processor access is scoped only to the GUIDs and features specified in this request. Before requesting an authorization code which includes a member in the scope, clients must have verified that member.

```php
function requestAuthorizationCode(string $acceptVersion, AuthorizationCodeRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`AuthorizationCodeRequestBody`](../../doc/models/authorization-code-request-body.md) | Body, Required | The scope for the authorization code. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AuthorizationCodeResponseBody`](../../doc/models/authorization-code-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$body = AuthorizationCodeRequestBodyBuilder::init()->build();

$processorTokenApi = $client->getProcessorTokenApi();
$apiResponse = $processorTokenApi->requestAuthorizationCode(
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AuthorizationCodeResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Tokens

View a list of tokens that exist for a user, member, or account.

```php
function listTokens(string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TokenResponseBody`](../../doc/models/token-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$processorTokenApi = $client->getProcessorTokenApi();
$apiResponse = $processorTokenApi->listTokens($acceptVersion);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TokenResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Request Account Number

Get account information such as routing number and account number, scoped to your access token.

```php
function requestAccountNumber(string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ProcessorAccountNumberBody`](../../doc/models/processor-account-number-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$processorTokenApi = $client->getProcessorTokenApi();
$apiResponse = $processorTokenApi->requestAccountNumber($acceptVersion);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ProcessorAccountNumberBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Check Real Time Account Balance

Check the real-time account balance using your access token.

```php
function checkRealTimeAccountBalance(string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$processorTokenApi = $client->getProcessorTokenApi();
$apiResponse = $processorTokenApi->checkRealTimeAccountBalance($acceptVersion);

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


# Read Account Balance

Read the account balance (Processors Only)

```php
function readAccountBalance(string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`PaymentAccountBody`](../../doc/models/payment-account-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$processorTokenApi = $client->getProcessorTokenApi();
$apiResponse = $processorTokenApi->readAccountBalance($acceptVersion);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'PaymentAccountBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Account Owner Info

Get account owner information (Processors Only)

```php
function getAccountOwnerInfo(string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ProcessorOwnerBody`](../../doc/models/processor-owner-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$processorTokenApi = $client->getProcessorTokenApi();
$apiResponse = $processorTokenApi->getAccountOwnerInfo($acceptVersion);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ProcessorOwnerBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

