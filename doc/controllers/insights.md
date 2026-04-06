# Insights

Use these endpoints to build customizable user experiences in UIs powered by our Financial Insights data.

With Financial Insights, your users will receive personalized insights based on their transaction history.

Want to learn more about the product? See [Financial Insights](docs.mx.com/products/experience/insights).

Looking for a guide to use these endpoints? See [Build Your Own Insights UI](docs.mx.com/products/experience/insights/integration-guides/insights-api-guide).

```php
$insightsApi = $client->getInsightsApi();
```

## Class Name

`InsightsApi`

## Methods

* [List Insights by Account](../../doc/controllers/insights.md#list-insights-by-account)
* [List Insights User](../../doc/controllers/insights.md#list-insights-user)
* [List Categories Insight](../../doc/controllers/insights.md#list-categories-insight)
* [List Accounts Insight](../../doc/controllers/insights.md#list-accounts-insight)
* [List Merchants Insight](../../doc/controllers/insights.md#list-merchants-insight)
* [List Scheduled Payments Insight](../../doc/controllers/insights.md#list-scheduled-payments-insight)
* [List Transactions Insight](../../doc/controllers/insights.md#list-transactions-insight)
* [Read Insight User](../../doc/controllers/insights.md#read-insight-user)
* [Update Insight](../../doc/controllers/insights.md#update-insight)
* [List Insights by Transaction](../../doc/controllers/insights.md#list-insights-by-transaction)


# List Insights by Account

Use this endpoint to list all insights associated with an account GUID.

```php
function listInsightsByAccount(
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
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InsightsResponseBody`](../../doc/models/insights-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->listInsightsByAccount(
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
    echo 'InsightsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Insights User

Use this endpoint to list all the insights associated with the user.

```php
function listInsightsUser(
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
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InsightsResponseBody`](../../doc/models/insights-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->listInsightsUser(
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
    echo 'InsightsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Categories Insight

Use this endpoint to list all the categories associated with the insight.

```php
function listCategoriesInsight(
    string $acceptVersion,
    string $userGuid,
    string $insightGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$insightGuid = 'BET-1234-abcd';

$page = 1;

$recordsPerPage = 10;

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->listCategoriesInsight(
    $acceptVersion,
    $userGuid,
    $insightGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CategoriesResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Accounts Insight

Use this endpoint to list all the accounts associated with the insight.

```php
function listAccountsInsight(
    string $acceptVersion,
    string $userGuid,
    string $insightGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AccountsResponseBody`](../../doc/models/accounts-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$insightGuid = 'BET-1234-abcd';

$page = 1;

$recordsPerPage = 10;

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->listAccountsInsight(
    $acceptVersion,
    $userGuid,
    $insightGuid,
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


# List Merchants Insight

Use this endpoint to list all the merchants associated with the insight.

```php
function listMerchantsInsight(
    string $acceptVersion,
    string $userGuid,
    string $insightGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MerchantsResponseBody`](../../doc/models/merchants-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$insightGuid = 'BET-1234-abcd';

$page = 1;

$recordsPerPage = 10;

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->listMerchantsInsight(
    $acceptVersion,
    $userGuid,
    $insightGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'MerchantsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Scheduled Payments Insight

Use this endpoint to list all the scheduled payments associated with the insight.

```php
function listScheduledPaymentsInsight(
    string $acceptVersion,
    string $userGuid,
    string $insightGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ScheduledPaymentsResponseBody`](../../doc/models/scheduled-payments-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$insightGuid = 'BET-1234-abcd';

$page = 1;

$recordsPerPage = 10;

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->listScheduledPaymentsInsight(
    $acceptVersion,
    $userGuid,
    $insightGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ScheduledPaymentsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Transactions Insight

Use this endpoint to list all the transactions associated with the insight.

```php
function listTransactionsInsight(
    string $acceptVersion,
    string $userGuid,
    string $insightGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBody`](../../doc/models/transactions-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$insightGuid = 'BET-1234-abcd';

$page = 1;

$recordsPerPage = 10;

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->listTransactionsInsight(
    $acceptVersion,
    $userGuid,
    $insightGuid,
    $page,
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


# Read Insight User

Use this endpoint to read the attributes of an insight according to its unique GUID.

```php
function readInsightUser(string $acceptVersion, string $userGuid, string $insightGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InsightResponseBody`](../../doc/models/insight-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$insightGuid = 'BET-1234-abcd';

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->readInsightUser(
    $acceptVersion,
    $userGuid,
    $insightGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InsightResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Insight

Use this endpoint to update the attributes of an insight according to its unique GUID.

```php
function updateInsight(
    string $acceptVersion,
    string $userGuid,
    string $insightGuid,
    InsightUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `insightGuid` | `string` | Template, Required | The unique identifier for the insight. Defined by MX. |
| `body` | [`InsightUpdateRequestBody`](../../doc/models/insight-update-request-body.md) | Body, Required | The insight to be updated (None of these parameters are required, but the user object cannot be empty.) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InsightResponse`](../../doc/models/insight-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$insightGuid = 'BET-1234-abcd';

$body = InsightUpdateRequestBodyBuilder::init()->build();

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->updateInsight(
    $acceptVersion,
    $userGuid,
    $insightGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InsightResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Insights by Transaction

Use this endpoint to list all insights associated with a transaction GUID.

```php
function listInsightsByTransaction(
    string $acceptVersion,
    string $transactionGuid,
    string $userGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`InsightsResponseBody`](../../doc/models/insights-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$insightsApi = $client->getInsightsApi();
$apiResponse = $insightsApi->listInsightsByTransaction(
    $acceptVersion,
    $transactionGuid,
    $userGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'InsightsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

