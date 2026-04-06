# Budgets

Use these endpoints to create and manage budgets for your end users.

You can create a budget for a specific category or autogenerate a budget for several categories based on existing transactions.

Each budget has a `category_guid`, relating to one of the [categories](docs.mx.com/api-reference/platform-api/reference/categories#default-categories-and-subcategories).

```php
$budgetsApi = $client->getBudgetsApi();
```

## Class Name

`BudgetsApi`

## Methods

* [Auto Generate Budgets](../../doc/controllers/budgets.md#auto-generate-budgets)
* [Create Budget](../../doc/controllers/budgets.md#create-budget)
* [List All Budgets](../../doc/controllers/budgets.md#list-all-budgets)
* [Read Specific Budget](../../doc/controllers/budgets.md#read-specific-budget)
* [Update Specific Budget](../../doc/controllers/budgets.md#update-specific-budget)
* [Delete Budget](../../doc/controllers/budgets.md#delete-budget)


# Auto Generate Budgets

This endpoint will automatically create budgets for several categories based on existing transactions; these budgets are returned as an array. Specifically, budgets will only be generated if the `user` has at least one `transaction` in a given category during each of the two previous calendar months. For example, if the request is made on March 6, and there is at least one "Bills & Utilities" `transaction` in both January and February, a budget will be generated for "Bills & Utilities." If there are two "Bills & Utilities" transactions in February but none in January, no budget will be generated for that category. If budgets already exist for particular categories, new budgets will be generated and returned based on the available transactions. If one or more budgets remain unchanged, they will nevertheless be returned in the response. If no transaction data for the `user` meet the above criteria, a `422 Unprocessable Entity` error will be returned with status code 4221 along with the message, `There aren't enough transactions to automatically create any budgets`.

```php
function autoGenerateBudgets(string $acceptVersion, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$budgetsApi = $client->getBudgetsApi();
$apiResponse = $budgetsApi->autoGenerateBudgets(
    $acceptVersion,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BudgetResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Budget

Create a budget. This endpoint accepts the optional `MX-Skip-Webhook` header and `skip_webhook` parameter. You cannot create a duplicate budget. For example, if you attempt to create a budget for "Gas", but that budget already exist, the request will fail. You can retrieve a list of all existing categories by using the List Categories endpoint.

```php
function createBudget(string $acceptVersion, string $userGuid, BudgetCreateRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`BudgetCreateRequestBody`](../../doc/models/budget-create-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = BudgetCreateRequestBodyBuilder::init()->build();

$budgetsApi = $client->getBudgetsApi();
$apiResponse = $budgetsApi->createBudget(
    $acceptVersion,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BudgetResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List All Budgets

List all budgets

```php
function listAllBudgets(string $acceptVersion, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$budgetsApi = $client->getBudgetsApi();
$apiResponse = $budgetsApi->listAllBudgets(
    $acceptVersion,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BudgetResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Specific Budget

Read a specific budget.

```php
function readSpecificBudget(string $acceptVersion, string $userGuid, string $budgetGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `string` | Template, Required | The unique identifier for the budget. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$budgetGuid = 'budget_guid6';

$budgetsApi = $client->getBudgetsApi();
$apiResponse = $budgetsApi->readSpecificBudget(
    $acceptVersion,
    $userGuid,
    $budgetGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BudgetResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Specific Budget

Update a specific budget.

```php
function updateSpecificBudget(
    string $acceptVersion,
    string $userGuid,
    string $budgetGuid,
    ?BudgetUpdateRequestBody $body = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `string` | Template, Required | The unique identifier for the budget. Defined by MX. |
| `body` | [`?BudgetUpdateRequestBody`](../../doc/models/budget-update-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BudgetResponseBody`](../../doc/models/budget-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$budgetGuid = 'budget_guid6';

$budgetsApi = $client->getBudgetsApi();
$apiResponse = $budgetsApi->updateSpecificBudget(
    $acceptVersion,
    $userGuid,
    $budgetGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BudgetResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Budget

Delete a budget.

```php
function deleteBudget(string $acceptVersion, string $userGuid, string $budgetGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `budgetGuid` | `string` | Template, Required | The unique identifier for the budget. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$budgetGuid = 'budget_guid6';

$budgetsApi = $client->getBudgetsApi();
$apiResponse = $budgetsApi->deleteBudget(
    $acceptVersion,
    $userGuid,
    $budgetGuid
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

