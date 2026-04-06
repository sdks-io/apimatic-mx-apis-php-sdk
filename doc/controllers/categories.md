# Categories

A `transaction` can have its `category` set to one of MX’s default categories or a custom category for a specific `user`.

See [Default Categories and Subcategories](docs.mx.com/api-reference/platform-api/reference/categories#default-categories-and-subcategories) for a complete list.

```php
$categoriesApi = $client->getCategoriesApi();
```

## Class Name

`CategoriesApi`

## Methods

* [List Default Categories](../../doc/controllers/categories.md#list-default-categories)
* [Read Default Category](../../doc/controllers/categories.md#read-default-category)
* [List Date Range Category Totals by Account](../../doc/controllers/categories.md#list-date-range-category-totals-by-account)
* [List Category Totals by User](../../doc/controllers/categories.md#list-category-totals-by-user)
* [List Categories](../../doc/controllers/categories.md#list-categories)
* [Create Category](../../doc/controllers/categories.md#create-category)
* [List Default Categories by User](../../doc/controllers/categories.md#list-default-categories-by-user)
* [Delete Category](../../doc/controllers/categories.md#delete-category)
* [Read Category](../../doc/controllers/categories.md#read-category)
* [Update Category](../../doc/controllers/categories.md#update-category)


# List Default Categories

Use this endpoint to retrieve a list of all the default categories and subcategories offered within the MX Platform API. In other words, each item in the returned list will have its `is_default` field set to `true`. There are currently 119 default categories and subcategories. Both the _list default categories_ and _list default categories by user_ endpoints return the same results. The different routes are provided for convenience.

```php
function listDefaultCategories(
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
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$page = 1;

$recordsPerPage = 10;

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->listDefaultCategories(
    $acceptVersion,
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


# Read Default Category

Use this endpoint to read the attributes of a default category.

```php
function readDefaultCategory(string $acceptVersion, string $categoryGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$categoryGuid = 'CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874';

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->readDefaultCategory(
    $acceptVersion,
    $categoryGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CategoryResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Date Range Category Totals by Account

Returns a list of categories that have transactions dated within the provided date range, and the total of all transactions that belong to each category.

```php
function listDateRangeCategoryTotalsByAccount(
    string $acceptVersion,
    string $userGuid,
    string $accountGuid,
    string $fromDate,
    string $toDate
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `fromDate` | `string` | Query, Required | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `string` | Query, Required | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DateRangeCategoryTotalsResponseBody`](../../doc/models/date-range-category-totals-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$fromDate = '2024-02-01';

$toDate = '2024-08-28';

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->listDateRangeCategoryTotalsByAccount(
    $acceptVersion,
    $userGuid,
    $accountGuid,
    $fromDate,
    $toDate
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DateRangeCategoryTotalsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Category Totals by User

Returns a list of categories that have transactions dated within the provided date range, and the total of all transactions that belong to each category.

```php
function listCategoryTotalsByUser(
    string $acceptVersion,
    string $userGuid,
    string $fromDate,
    string $toDate
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `fromDate` | `string` | Query, Required | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `string` | Query, Required | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DateRangeCategoryTotalsResponseBody`](../../doc/models/date-range-category-totals-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$fromDate = '2024-02-01';

$toDate = '2024-08-28';

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->listCategoryTotalsByUser(
    $acceptVersion,
    $userGuid,
    $fromDate,
    $toDate
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DateRangeCategoryTotalsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Categories

Use this endpoint to list all categories associated with a `user`, including both default and custom categories.

```php
function listCategories(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->listCategories(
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
    echo 'CategoriesResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Category

Use this endpoint to create a new custom category for a specific `user`.

```php
function createCategory(string $acceptVersion, string $userGuid, CategoryCreateRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`CategoryCreateRequestBody`](../../doc/models/category-create-request-body.md) | Body, Required | Custom category object to be created |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = CategoryCreateRequestBodyBuilder::init()->build();

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->createCategory(
    $acceptVersion,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CategoryResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Default Categories by User

Use this endpoint to retrieve a list of all the default categories and subcategories, scoped by user, offered within the MX Platform API. In other words, each item in the returned list will have its `is_default` field set to `true`. There are currently 119 default categories and subcategories. Both the _list default categories_ and _list default categories by user_ endpoints return the same results. The different routes are provided for convenience.

```php
function listDefaultCategoriesByUser(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->listDefaultCategoriesByUser(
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
    echo 'CategoriesResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Category

Use this endpoint to delete a specific custom category according to its unique GUID. The API will respond with an empty object and a status of `204 No Content`.

```php
function deleteCategory(string $acceptVersion, string $categoryGuid, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$categoryGuid = 'CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->deleteCategory(
    $acceptVersion,
    $categoryGuid,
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


# Read Category

Use this endpoint to read the attributes of either a default category or a custom category.

```php
function readCategory(string $acceptVersion, string $categoryGuid, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$categoryGuid = 'CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->readCategory(
    $acceptVersion,
    $categoryGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CategoryResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Category

Use this endpoint to update the attributes of a custom category according to its unique GUID.

```php
function updateCategory(
    string $acceptVersion,
    string $categoryGuid,
    string $userGuid,
    CategoryUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`CategoryUpdateRequestBody`](../../doc/models/category-update-request-body.md) | Body, Required | Category object to be updated (While no single parameter is required, the `category` object cannot be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$categoryGuid = 'CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = CategoryUpdateRequestBodyBuilder::init()->build();

$categoriesApi = $client->getCategoriesApi();
$apiResponse = $categoriesApi->updateCategory(
    $acceptVersion,
    $categoryGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CategoryResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

