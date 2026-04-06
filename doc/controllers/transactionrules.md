# Transactionrules

```php
$transactionrulesApi = $client->getTransactionrulesApi();
```

## Class Name

`TransactionrulesApi`

## Methods

* [List Transaction Rules](../../doc/controllers/transactionrules.md#list-transaction-rules)
* [Create Transaction Rule](../../doc/controllers/transactionrules.md#create-transaction-rule)
* [Read Transaction Rule](../../doc/controllers/transactionrules.md#read-transaction-rule)
* [Update Transaction Rule](../../doc/controllers/transactionrules.md#update-transaction-rule)


# List Transaction Rules

Use this endpoint to read the attributes of all existing transaction rules belonging to the user.

```php
function listTransactionRules(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionRulesResponseBody`](../../doc/models/transaction-rules-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$transactionRulesApi = $client->getTransactionRulesApi();
$apiResponse = $transactionRulesApi->listTransactionRules(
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
    echo 'TransactionRulesResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Transaction Rule

Use this endpoint to create a new transaction rule. The newly-created `transaction_rule` object will be returned if successful.

For more information about transaction rules, see the [Transaction Rules Guide](/products/experience/pfm/integration-guides/personalization/transaction-rules).

```php
function createTransactionRule(
    string $acceptVersion,
    string $userGuid,
    TransactionRuleCreateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TransactionRuleCreateRequestBody`](../../doc/models/transaction-rule-create-request-body.md) | Body, Required | TransactionRule object to be created with optional parameters (description) and required parameters (category_guid and match_description) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = TransactionRuleCreateRequestBodyBuilder::init()->build();

$transactionRulesApi = $client->getTransactionRulesApi();
$apiResponse = $transactionRulesApi->createTransactionRule(
    $acceptVersion,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionRuleResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Transaction Rule

Use this endpoint to read the attributes of an existing transaction rule based on the rule’s unique GUID.

```php
function readTransactionRule(string $acceptVersion, string $transactionRuleGuid, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `string` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$transactionRuleGuid = 'TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$transactionRulesApi = $client->getTransactionRulesApi();
$apiResponse = $transactionRulesApi->readTransactionRule(
    $acceptVersion,
    $transactionRuleGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionRuleResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Transaction Rule

Use this endpoint to update the attributes of a specific transaction rule based on its unique GUID. The API will respond with the updated transaction_rule object. Any attributes not provided will be left unchanged.

For more information about transaction rules, see the [Transaction Rules Guide](/products/experience/pfm/integration-guides/personalization/transaction-rules).

```php
function updateTransactionRule(
    string $acceptVersion,
    string $transactionRuleGuid,
    string $userGuid,
    TransactionRuleUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `string` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TransactionRuleUpdateRequestBody`](../../doc/models/transaction-rule-update-request-body.md) | Body, Required | TransactionRule object to be updated |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$transactionRuleGuid = 'TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = TransactionRuleUpdateRequestBodyBuilder::init()->build();

$transactionRulesApi = $client->getTransactionRulesApi();
$apiResponse = $transactionRulesApi->updateTransactionRule(
    $acceptVersion,
    $transactionRuleGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionRuleResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

