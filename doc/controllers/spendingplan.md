# Spendingplan

```php
$spendingplanApi = $client->getSpendingplanApi();
```

## Class Name

`SpendingplanApi`

## Methods

* [Create Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#create-spending-plan-iteration-item)
* [List Spending Plan Iteration Items](../../doc/controllers/spendingplan.md#list-spending-plan-iteration-items)
* [Create Spending Plan](../../doc/controllers/spendingplan.md#create-spending-plan)
* [List Spending Plans](../../doc/controllers/spendingplan.md#list-spending-plans)
* [Delete Spending Plan Account](../../doc/controllers/spendingplan.md#delete-spending-plan-account)
* [Read Spending Plan Account](../../doc/controllers/spendingplan.md#read-spending-plan-account)
* [Delete Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#delete-spending-plan-iteration-item)
* [Read Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#read-spending-plan-iteration-item)
* [Update Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#update-spending-plan-iteration-item)
* [Delete Spending Plan](../../doc/controllers/spendingplan.md#delete-spending-plan)
* [Read Spending Plan User](../../doc/controllers/spendingplan.md#read-spending-plan-user)
* [List Spending Plan Accounts](../../doc/controllers/spendingplan.md#list-spending-plan-accounts)
* [List Spending Plan Iterations](../../doc/controllers/spendingplan.md#list-spending-plan-iterations)
* [Read Current Spending Plan Iteration](../../doc/controllers/spendingplan.md#read-current-spending-plan-iteration)
* [Read Spending Plan Iteration](../../doc/controllers/spendingplan.md#read-spending-plan-iteration)


# Create Spending Plan Iteration Item

This endpoint creates a new `spending_plan_iteration_item`.

```php
function createSpendingPlanIterationItem(
    string $acceptVersion,
    string $spendingPlanGuid,
    string $userGuid,
    SpendingPlanIterationItemCreateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`SpendingPlanIterationItemCreateRequestBody`](../../doc/models/spending-plan-iteration-item-create-request-body.md) | Body, Required | Iteration item to be created with required parameter (planned_amount) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = SpendingPlanIterationItemCreateRequestBodyBuilder::init(
    61.11
)
    ->categoryGuid('CAT-b6d61a19-30a7-e852-2703-bdfb4072289e')
    ->itemType(1)
    ->scheduledPaymentGuid('SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b')
    ->topLevelCategoryGuid('CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8')
    ->build();

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->createSpendingPlanIterationItem(
    $acceptVersion,
    $spendingPlanGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanIterationItemResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Spending Plan Iteration Items

Use this endpoint to list all the spending plan `iteration_items` associated with the `iteration`.

```php
function listSpendingPlanIterationItems(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanIterationItemsResponseBody`](../../doc/models/spending-plan-iteration-items-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->listSpendingPlanIterationItems(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanIterationItemsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Spending Plan

This endpoint creates a new `spending_plan` for the user.

```php
function createSpendingPlan(string $acceptVersion, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanResponse`](../../doc/models/spending-plan-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->createSpendingPlan(
    $acceptVersion,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Spending Plans

Use this endpoint to list all the spending plans associated with the user.

```php
function listSpendingPlans(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlansResponseBody`](../../doc/models/spending-plans-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->listSpendingPlans(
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
    echo 'SpendingPlansResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Spending Plan Account

Use this endpoint to delete a `spending_plan_account`.

```php
function deleteSpendingPlanAccount(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    string $spendingPlanAccountGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `spendingPlanAccountGuid` | `string` | Template, Required | The unique ID for the specified account. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$spendingPlanAccountGuid = 'ACT-e9f80fee-84da-7s7r-9a5e-0346g4279b4c';

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->deleteSpendingPlanAccount(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $spendingPlanAccountGuid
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


# Read Spending Plan Account

Use this endpoint to read the attributes of a specific spending plan account according to its unique GUID.

```php
function readSpendingPlanAccount(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    string $spendingPlanAccountGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `spendingPlanAccountGuid` | `string` | Template, Required | The unique ID for the specified account. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanAccountResponse`](../../doc/models/spending-plan-account-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$spendingPlanAccountGuid = 'ACT-e9f80fee-84da-7s7r-9a5e-0346g4279b4c';

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->readSpendingPlanAccount(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $spendingPlanAccountGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanAccountResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Spending Plan Iteration Item

Use this endpoint to delete a spending plan `iteration_item`.

```php
function deleteSpendingPlanIterationItem(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    string $iterationItemGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$iterationItemGuid = 'SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3';

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->deleteSpendingPlanIterationItem(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $iterationItemGuid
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


# Read Spending Plan Iteration Item

Use this endpoint to read the attributes of a specific spending plan `iteration_item` according to its unique GUID.

```php
function readSpendingPlanIterationItem(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    string $iterationItemGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$iterationItemGuid = 'SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3';

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->readSpendingPlanIterationItem(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $iterationItemGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanIterationItemResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Spending Plan Iteration Item

Use this endpoint to update an existing `spending_plan_iteration_item`.

```php
function updateSpendingPlanIterationItem(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    string $iterationItemGuid,
    SpendingPlanIterationItemCreateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |
| `body` | [`SpendingPlanIterationItemCreateRequestBody`](../../doc/models/spending-plan-iteration-item-create-request-body.md) | Body, Required | Iteration item to be updated with required parameter (planned_amount) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$iterationItemGuid = 'SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3';

$body = SpendingPlanIterationItemCreateRequestBodyBuilder::init(
    61.11
)
    ->categoryGuid('CAT-b6d61a19-30a7-e852-2703-bdfb4072289e')
    ->itemType(1)
    ->scheduledPaymentGuid('SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b')
    ->topLevelCategoryGuid('CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8')
    ->build();

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->updateSpendingPlanIterationItem(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $iterationItemGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanIterationItemResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Spending Plan

Use this endpoint to delete a user's `spending_plan`.

```php
function deleteSpendingPlan(string $acceptVersion, string $userGuid, string $spendingPlanGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->deleteSpendingPlan(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid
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


# Read Spending Plan User

Use this endpoint to read the attributes of a specific spending plan according to its unique GUID.

```php
function readSpendingPlanUser(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanResponse`](../../doc/models/spending-plan-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->readSpendingPlanUser(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Spending Plan Accounts

Use this endpoint to list all the spending plan accounts associated with the spending plan.

```php
function listSpendingPlanAccounts(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanAccountsResponse`](../../doc/models/spending-plan-accounts-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->listSpendingPlanAccounts(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanAccountsResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Spending Plan Iterations

Use this endpoint to list all the spending plan `iterations` associated with the `spending_plan`.

```php
function listSpendingPlanIterations(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanIterationsResponse`](../../doc/models/spending-plan-iterations-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->listSpendingPlanIterations(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanIterationsResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Current Spending Plan Iteration

Use this endpoint to read the attributes of the current spending plan `iteration`.

```php
function readCurrentSpendingPlanIteration(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanIterationResponse`](../../doc/models/spending-plan-iteration-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->readCurrentSpendingPlanIteration(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanIterationResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Spending Plan Iteration

Use this endpoint to read the attributes of a specific spending plan `iteration` according to its `iteration_number`.

```php
function readSpendingPlanIteration(
    string $acceptVersion,
    string $userGuid,
    string $spendingPlanGuid,
    int $iterationNumber,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationNumber` | `int` | Template, Required | The current iteration number for the spending plan `iteration`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SpendingPlanIterationResponse`](../../doc/models/spending-plan-iteration-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

$iterationNumber = 1;

$page = 1;

$recordsPerPage = 10;

$spendingPlanApi = $client->getSpendingPlanApi();
$apiResponse = $spendingPlanApi->readSpendingPlanIteration(
    $acceptVersion,
    $userGuid,
    $spendingPlanGuid,
    $iterationNumber,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SpendingPlanIterationResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

