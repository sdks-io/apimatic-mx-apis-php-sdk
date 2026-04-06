# Transactions

Transactions represent any instance in which money moves into or out of an account. This could be a purchase at a business, a payroll deposit, a transfer from one account to another, an ATM withdrawal, and so on.

Transactions are created automatically when a member is successfully aggregated.

Each `transaction` belongs to only one `account`.

For more info, see [Transactions Overview](docs.mx.com/api-reference/reference/transactions).

```php
$transactionsApi = $client->getTransactionsApi();
```

## Class Name

`TransactionsApi`

## Methods

* [Enhance Transactions](../../doc/controllers/transactions.md#enhance-transactions)
* [Create Manual Transaction](../../doc/controllers/transactions.md#create-manual-transaction)
* [List Transactions by Account](../../doc/controllers/transactions.md#list-transactions-by-account)
* [List Transactions by Account per Member](../../doc/controllers/transactions.md#list-transactions-by-account-per-member)
* [Extend History](../../doc/controllers/transactions.md#extend-history)
* [List Transactions by Member](../../doc/controllers/transactions.md#list-transactions-by-member)
* [List Transactions by Tag](../../doc/controllers/transactions.md#list-transactions-by-tag)
* [Delete Transaction Rule](../../doc/controllers/transactions.md#delete-transaction-rule)
* [List Transactions](../../doc/controllers/transactions.md#list-transactions)
* [Read Transaction](../../doc/controllers/transactions.md#read-transaction)
* [Update Transaction](../../doc/controllers/transactions.md#update-transaction)
* [Delete Manual Transactions](../../doc/controllers/transactions.md#delete-manual-transactions)
* [Read Transaction by Account](../../doc/controllers/transactions.md#read-transaction-by-account)
* [Update Transaction by Account](../../doc/controllers/transactions.md#update-transaction-by-account)
* [Repeating Transactions](../../doc/controllers/transactions.md#repeating-transactions)
* [Specific Repeating Transaction](../../doc/controllers/transactions.md#specific-repeating-transaction)
* [Delete Split Transactions](../../doc/controllers/transactions.md#delete-split-transactions)
* [Create Split Transactions](../../doc/controllers/transactions.md#create-split-transactions)
* [Delete Split Transactionsby Account](../../doc/controllers/transactions.md#delete-split-transactionsby-account)
* [Create Split Transactionsby Account](../../doc/controllers/transactions.md#create-split-transactionsby-account)


# Enhance Transactions

Use this endpoint to categorize, cleanse, and classify transactions. These transactions are not  persisted or stored on the MX platform. <br /><br />For more information on returned data, please  see the [Enhanced Transactions fields guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions).

```php
function enhanceTransactions(string $acceptVersion, EnhanceTransactionsRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`EnhanceTransactionsRequestBody`](../../doc/models/enhance-transactions-request-body.md) | Body, Required | Transaction object to be enhanced |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`EnhanceTransactionsResponseBody`](../../doc/models/enhance-transactions-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$body = EnhanceTransactionsRequestBodyBuilder::init()->build();

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->enhanceTransactions(
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'EnhanceTransactionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Manual Transaction

This endpoint can only be used to create manual transactions that are under a manual account. This endpoint accepts the optional MX-Skip-Webhook header and `skip_webhook` parameter.

```php
function createManualTransaction(
    string $acceptVersion,
    string $userGuid,
    string $accountGuid,
    TransactionCreateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `body` | [`TransactionCreateRequestBody`](../../doc/models/transaction-create-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionCreateResponseBody`](../../doc/models/transaction-create-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$body = TransactionCreateRequestBodyBuilder::init()->build();

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->createManualTransaction(
    $acceptVersion,
    $userGuid,
    $accountGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionCreateResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Transactions by Account

Requests to this endpoint return a list of transactions associated with the specified account. <br /><br /> Enhanced transaction data may be requested using the `includes` parameter. To use this optional parameter,  the value should include the optional metadata requested such as `repeating_transactions`, `merchants`,  `classifications`, `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```php
function listTransactionsByAccount(
    string $acceptVersion,
    string $userGuid,
    string $accountGuid,
    ?int $page = null,
    ?int $recordsPerPage = null,
    ?string $fromDate = null,
    ?string $toDate = null,
    ?string $fromCreatedAt = null,
    ?string $toCreatedAt = null,
    ?string $fromUpdatedAt = null,
    ?string $toUpdatedAt = null,
    ?string $includes = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `?string` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `?string` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `?string` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `?string` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `?string` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `?string` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `includes` | `?string` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

$page = 1;

$recordsPerPage = 10;

$fromDate = '1666936800';

$toDate = '1698472800';

$fromCreatedAt = '1666936800';

$toCreatedAt = '1698472800';

$fromUpdatedAt = '1666936800';

$toUpdatedAt = '1698472800';

$includes = 'repeating_transactions,merchants,classifications,geolocations';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->listTransactionsByAccount(
    $acceptVersion,
    $userGuid,
    $accountGuid,
    $page,
    $recordsPerPage,
    $fromDate,
    $toDate,
    $fromCreatedAt,
    $toCreatedAt,
    $fromUpdatedAt,
    $toUpdatedAt,
    $includes
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionsResponseBodyIncludes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Transactions by Account per Member

Requests to this endpoint return a list of transactions associated with the specified account. <br /><br /> Enhanced transaction data may be requested using the `includes` parameter. To use this optional parameter,  the value should include the optional metadata requested such as `repeating_transactions`, `merchants`,  `classifications`, `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```php
function listTransactionsByAccountPerMember(
    string $acceptVersion,
    string $userIdentifier,
    string $accountIdentifier,
    string $memberIdentifier,
    ?int $page = null,
    ?int $recordsPerPage = null,
    ?string $fromDate = null,
    ?string $toDate = null,
    ?string $fromCreatedAt = null,
    ?string $toCreatedAt = null,
    ?string $fromUpdatedAt = null,
    ?string $toUpdatedAt = null,
    ?string $includes = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `string` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `?string` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `?string` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `?string` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `?string` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `?string` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `?string` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `includes` | `?string` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$accountIdentifier = 'account_identifier0';

$memberIdentifier = 'member_identifier8';

$page = 1;

$recordsPerPage = 10;

$fromDate = '1666936800';

$toDate = '1698472800';

$fromCreatedAt = '1666936800';

$toCreatedAt = '1698472800';

$fromUpdatedAt = '1666936800';

$toUpdatedAt = '1698472800';

$includes = 'repeating_transactions,merchants,classifications,geolocations';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->listTransactionsByAccountPerMember(
    $acceptVersion,
    $userIdentifier,
    $accountIdentifier,
    $memberIdentifier,
    $page,
    $recordsPerPage,
    $fromDate,
    $toDate,
    $fromCreatedAt,
    $toCreatedAt,
    $fromUpdatedAt,
    $toUpdatedAt,
    $includes
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionsResponseBodyIncludes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Extend History

Some institutions allow developers to access an extended transaction history with up to 24 months of data associated with a particular member. The process for fetching and then reading this extended transaction history is much like standard aggregation, and it may trigger multi-factor authentication.

```php
function extendHistory(string $acceptVersion, string $memberIdentifier, string $userIdentifier): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$memberIdentifier = 'member_identifier8';

$userIdentifier = 'user_identifier6';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->extendHistory(
    $acceptVersion,
    $memberIdentifier,
    $userIdentifier
);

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


# List Transactions by Member

Requests to this endpoint return a list of transactions associated with the specified  `member`, across all accounts associated with that `member`. <br /><br />Enhanced transaction data  may be requested using the `includes` parameter. To use this optional parameter, the value should  include the optional metadata requested such as `repeating_transactions`, `merchants`, `classifications`,  `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```php
function listTransactionsByMember(
    string $acceptVersion,
    string $userIdentifier,
    string $memberIdentifier,
    ?int $page = null,
    ?int $recordsPerPage = null,
    ?string $fromDate = null,
    ?string $toDate = null,
    ?string $fromCreatedAt = null,
    ?string $toCreatedAt = null,
    ?string $fromTimestamp = null,
    ?string $toTimestamp = null,
    ?string $fromUpdatedAt = null,
    ?string $toUpdatedAt = null,
    ?string $includes = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `?string` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `?string` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `?string` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `?string` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromTimestamp` | `?string` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toTimestamp` | `?string` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `?string` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `?string` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `includes` | `?string` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$memberIdentifier = 'member_identifier8';

$page = 1;

$recordsPerPage = 10;

$fromDate = '1666936800';

$toDate = '1698472800';

$fromCreatedAt = '1666936800';

$toCreatedAt = '1698472800';

$fromTimestamp = '1666936800';

$toTimestamp = '1698472800';

$fromUpdatedAt = '1666936800';

$toUpdatedAt = '1698472800';

$includes = 'repeating_transactions,merchants,classifications,geolocations';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->listTransactionsByMember(
    $acceptVersion,
    $userIdentifier,
    $memberIdentifier,
    $page,
    $recordsPerPage,
    $fromDate,
    $toDate,
    $fromCreatedAt,
    $toCreatedAt,
    $fromTimestamp,
    $toTimestamp,
    $fromUpdatedAt,
    $toUpdatedAt,
    $includes
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionsResponseBodyIncludes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Transactions by Tag

Use this endpoint to get a list of all transactions associated with a particular tag  according to the tag's unique GUID. This lists all transactions that have been assigned to a particular  tag using the create tagging endpoint. <br /><br />Enhanced transaction data may be requested using the  `includes` parameter. To use this optional parameter, the value should include the optional metadata  requested such as `repeating_transactions`, `merchants`, `classifications`, `geolocations`. For more  information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```php
function listTransactionsByTag(
    string $acceptVersion,
    string $userIdentifier,
    string $tagGuid,
    ?int $page = null,
    ?int $recordsPerPage = null,
    ?string $fromDate = null,
    ?string $toDate = null,
    ?string $fromCreatedAt = null,
    ?string $toCreatedAt = null,
    ?string $fromUpdatedAt = null,
    ?string $toUpdatedAt = null,
    ?string $includes = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `tagGuid` | `string` | Template, Required | The unique id for a `tag`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `?string` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `?string` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `?string` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `?string` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `?string` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `?string` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `includes` | `?string` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$tagGuid = 'TAG-aef36e72-6294-4c38-844d-e573e80aed52';

$page = 1;

$recordsPerPage = 10;

$fromDate = '1666936800';

$toDate = '1698472800';

$fromCreatedAt = '1666936800';

$toCreatedAt = '1698472800';

$fromUpdatedAt = '1666936800';

$toUpdatedAt = '1698472800';

$includes = 'repeating_transactions,merchants,classifications,geolocations';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->listTransactionsByTag(
    $acceptVersion,
    $userIdentifier,
    $tagGuid,
    $page,
    $recordsPerPage,
    $fromDate,
    $toDate,
    $fromCreatedAt,
    $toCreatedAt,
    $fromUpdatedAt,
    $toUpdatedAt,
    $includes
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionsResponseBodyIncludes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Transaction Rule

Use this endpoint to permanently delete a transaction rule based on its unique GUID.

```php
function deleteTransactionRule(
    string $acceptVersion,
    string $transactionRuleGuid,
    string $userGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `string` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$acceptVersion = 'v20250224';

$transactionRuleGuid = 'TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->deleteTransactionRule(
    $acceptVersion,
    $transactionRuleGuid,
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


# List Transactions

Requests to this endpoint return a list of transactions associated with the specified  `user`, across all members and accounts associated with that `user`. <br /><br />Enhanced transaction  data may be requested using the `includes` parameter. To use this optional parameter, the value should  include the optional metadata requested such as `repeating_transactions`, `merchants`, `classifications`,  `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```php
function listTransactions(
    string $acceptVersion,
    string $userIdentifier,
    ?int $page = null,
    ?int $recordsPerPage = null,
    ?string $fromDate = null,
    ?string $toDate = null,
    ?string $fromCreatedAt = null,
    ?string $toCreatedAt = null,
    ?string $fromUpdatedAt = null,
    ?string $toUpdatedAt = null,
    ?string $useCase = null,
    ?string $includes = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `fromDate` | `?string` | Query, Optional | Filter transactions from this date. This only supports unix timestamp format. Defaults to 120 days ago if not provided. |
| `toDate` | `?string` | Query, Optional | Filter transactions to this date (at midnight). This only supports unix timestamp format. Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `fromCreatedAt` | `?string` | Query, Optional | Filter transactions from the date the transaction was created. This only supports unix timestamp format. |
| `toCreatedAt` | `?string` | Query, Optional | Filter transaction to the date in which the transaction was created. This only supports unix timestamp format. |
| `fromUpdatedAt` | `?string` | Query, Optional | Filter transactions from the date in which the transaction was updated. This only supports unix timestamp format. |
| `toUpdatedAt` | `?string` | Query, Optional | Filter transactions to the date in which the transaction was updated. This only supports unix timestamp format. |
| `useCase` | `?string` | Query, Optional | The use case associated with the member. Valid values are `PFM` and `MONEY_MOVEMENT`. For example, you can append either `?use_case=PFM` or `?use_case=MONEY_MOVEMENT`. |
| `includes` | `?string` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$page = 1;

$recordsPerPage = 10;

$fromDate = '1666936800';

$toDate = '1698472800';

$fromCreatedAt = '1666936800';

$toCreatedAt = '1698472800';

$fromUpdatedAt = '1666936800';

$toUpdatedAt = '1698472800';

$includes = 'repeating_transactions,merchants,classifications,geolocations';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->listTransactions(
    $acceptVersion,
    $userIdentifier,
    $page,
    $recordsPerPage,
    $fromDate,
    $toDate,
    $fromCreatedAt,
    $toCreatedAt,
    $fromUpdatedAt,
    $toUpdatedAt,
    null,
    $includes
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionsResponseBodyIncludes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Transaction

Requests to this endpoint will return the attributes of the specified `transaction`. To  read a manual transaction, use the manual transaction guid in the path as the `transactionGuid`. <br /><br /> Enhanced transaction data may be requested using the `includes` parameter. To use this optional parameter,  the value should include the optional metadata requested such as `repeating_transactions`, `merchants`,  `classifications`, `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```php
function readTransaction(
    string $userGuid,
    string $transactionGuid,
    string $acceptVersion,
    ?string $includes = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `includes` | `?string` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```php
$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$acceptVersion = 'v20250224';

$includes = 'repeating_transactions,merchants,classifications,geolocations';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->readTransaction(
    $userGuid,
    $transactionGuid,
    $acceptVersion,
    $includes
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionsResponseBodyIncludes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Transaction

Use this endpoint to update the `description` of a specific transaction according to its unique GUID.

```php
function updateTransaction(
    string $userGuid,
    string $transactionGuid,
    string $acceptVersion,
    TransactionUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`TransactionUpdateRequestBody`](../../doc/models/transaction-update-request-body.md) | Body, Required | Transaction object to be updated with a new description |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```php
$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$acceptVersion = 'v20250224';

$body = TransactionUpdateRequestBodyBuilder::init()->build();

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->updateTransaction(
    $userGuid,
    $transactionGuid,
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Manual Transactions

Delete a manual transaction. In the path, use the manual transaction guid as the `transaction_guid`, such as `MAN-810828b0-5210-4878-9bd3-f4ce514f90c4`.

```php
function deleteManualTransactions(string $userGuid, string $transactionGuid, string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$acceptVersion = 'v20250224';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->deleteManualTransactions(
    $userGuid,
    $transactionGuid,
    $acceptVersion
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


# Read Transaction by Account

Requests to this endpoint will return the attributes of the specified `transaction`. To  read a manual transaction, use the manual transaction guid in the path as the `transactionGuid`. <br /><br /> Enhanced transaction data may be requested using the `includes` parameter. To use this optional parameter,  the value should include the optional metadata requested such as `repeating_transactions`, `merchants`,  `classifications`, `geolocations`. For more information, see the [Optional Enhancement Query Parameter guide](/api-reference/platform-api/reference/transactions-overview#enhanced-transactions#optional-enhancement-query-parameter).

```php
function readTransactionByAccount(
    string $userIdentifier,
    string $memberIdentifier,
    string $accountIdentifier,
    string $transactionIdentifier,
    string $acceptVersion,
    ?string $includes = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `string` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `transactionIdentifier` | `string` | Template, Required | Use either the transaction `id` you defined or the MX-defined transaction `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `includes` | `?string` | Query, Optional | Options for enhanced transactions. This query parameter is optional. Possible additional metadata: `repeating_transactions`, `merchants`, `classifications`, `geolocations`. The query value is format sensitive. To retrieve all available enhancements, append:<br><br>`?includes=repeating_transactions,merchants,classifications,geolocations`.<br><br>The query options may be combined to specific enhancements. For example, to request Repeating Transactions and Geolocation data, use:<br><br>`?includes=repeating_transactions,geolocations`.<br><br>- Repeating Transactions: Identifies transactions with predictable recurrence patterns (e.g., Bill, Income, Subscription).<br>- Merchants: Enriches transactions with merchant name.<br>- Classifications: Provides more insight into the type of money movement that is occurring on the transaction, whether it be retail or investments.<br>- Geolocation: Provides geographic metadata. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionsResponseBodyIncludes`](../../doc/models/transactions-response-body-includes.md).

## Example Usage

```php
$userIdentifier = 'user_identifier6';

$memberIdentifier = 'member_identifier8';

$accountIdentifier = 'account_identifier0';

$transactionIdentifier = 'transaction_identifier0';

$acceptVersion = 'v20250224';

$includes = 'repeating_transactions,merchants,classifications,geolocations';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->readTransactionByAccount(
    $userIdentifier,
    $memberIdentifier,
    $accountIdentifier,
    $transactionIdentifier,
    $acceptVersion,
    $includes
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionsResponseBodyIncludes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Transaction by Account

Use this endpoint to update the `description` of a specific transaction according to its unique GUID.

```php
function updateTransactionByAccount(
    string $userIdentifier,
    string $memberIdentifier,
    string $accountIdentifier,
    string $transactionIdentifier,
    string $acceptVersion,
    TransactionUpdateRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `string` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `transactionIdentifier` | `string` | Template, Required | Use either the transaction `id` you defined or the MX-defined transaction `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`TransactionUpdateRequestBody`](../../doc/models/transaction-update-request-body.md) | Body, Required | Transaction object to be updated with a new description |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```php
$userIdentifier = 'user_identifier6';

$memberIdentifier = 'member_identifier8';

$accountIdentifier = 'account_identifier0';

$transactionIdentifier = 'transaction_identifier0';

$acceptVersion = 'v20250224';

$body = TransactionUpdateRequestBodyBuilder::init()->build();

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->updateTransactionByAccount(
    $userIdentifier,
    $memberIdentifier,
    $accountIdentifier,
    $transactionIdentifier,
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TransactionResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Repeating Transactions

Retrieve a list of all recurring transactions for a user. <br /><br />For more see the [Repeating Transactions guide](/api-reference/platform-api/reference/transactions-overview#repeating-transactions).

```php
function repeatingTransactions(string $acceptVersion, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RepeatingTransactionsResponseBody`](../../doc/models/repeating-transactions-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->repeatingTransactions(
    $acceptVersion,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RepeatingTransactionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Specific Repeating Transaction

Get a Specific Repeating Transaction.

```php
function specificRepeatingTransaction(
    string $acceptVersion,
    string $userGuid,
    string $repeatingTransactionGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `repeatingTransactionGuid` | `string` | Template, Required | The unique id for a recurring transaction. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RepeatingTransactionsResponseBody`](../../doc/models/repeating-transactions-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$repeatingTransactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->specificRepeatingTransaction(
    $acceptVersion,
    $userGuid,
    $repeatingTransactionGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RepeatingTransactionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Split Transactions

This endpoint deletes all split transactions linked to a parent transaction, but it leaves the parent transaction active. This request will also update the parent transaction's has_been_split field to false. This endpoint accepts the optional MX-Skip-Webhook header.

```php
function deleteSplitTransactions(string $transactionGuid, string $userGuid, string $acceptVersion): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$acceptVersion = 'v20250224';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->deleteSplitTransactions(
    $transactionGuid,
    $userGuid,
    $acceptVersion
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


# Create Split Transactions

This endpoint creates two or more child transactions that are branched from a previous transaction. This endpoint allows you to link multiple categories, descriptions, and amounts to a parent transaction.  When a split transaction is created, the parent transaction's `has_been_split` field will automatically be updated to true and the child transactions' `parent_guid` will have the transaction guid of the parent. The total amount of the child transactions must equal the amount of the parent transaction. Once a transaction has been split it can't be split again.    In order to re-split a transaction, it must first be un-split. This can be done by calling the Delete Split Transactions endpoint. Calling this endpoint will delete the existing child transactions and update the parent transaction's `has_been_split` field to false. You can then re-split the parent transaction by calling Create Split Transaction again.

```php
function createSplitTransactions(
    string $transactionGuid,
    string $userGuid,
    string $acceptVersion,
    ?SplitTransactionRequestBody $body = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`?SplitTransactionRequestBody`](../../doc/models/split-transaction-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SplitTransactionsResponseBody`](../../doc/models/split-transactions-response-body.md).

## Example Usage

```php
$transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$acceptVersion = 'v20250224';

$body = SplitTransactionRequestBodyBuilder::init(
    SplitTransactionRequestBuilder::init(
        61.11
    )
        ->description('Chevron Gas')
        ->categoryGuid('CAT-b6d61a19-30a7-e852-2703-bdfb4072289e')
        ->memo('Chips and Soda')
        ->build()
)->build();

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->createSplitTransactions(
    $transactionGuid,
    $userGuid,
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SplitTransactionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Split Transactionsby Account

This endpoint deletes all split transactions linked to a parent transaction, but it leaves the parent transaction active. This request will also update the parent transaction's has_been_split field to false. This endpoint accepts the optional MX-Skip-Webhook header.

```php
function deleteSplitTransactionsbyAccount(
    string $userIdentifier,
    string $memberIdentifier,
    string $accountIdentifier,
    string $transactionIdentifier,
    string $acceptVersion
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `string` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `transactionIdentifier` | `string` | Template, Required | Use either the transaction `id` you defined or the MX-defined transaction `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$userIdentifier = 'user_identifier6';

$memberIdentifier = 'member_identifier8';

$accountIdentifier = 'account_identifier0';

$transactionIdentifier = 'transaction_identifier0';

$acceptVersion = 'v20250224';

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->deleteSplitTransactionsbyAccount(
    $userIdentifier,
    $memberIdentifier,
    $accountIdentifier,
    $transactionIdentifier,
    $acceptVersion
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


# Create Split Transactionsby Account

This endpoint creates two or more child transactions that are branched from a previous transaction. This endpoint allows you to link multiple categories, descriptions, and amounts to a parent transaction.  When a split transaction is created, the parent transaction's `has_been_split` field will automatically be updated to true and the child transactions' `parent_guid` will have the transaction guid of the parent. The total amount of the child transactions must equal the amount of the parent transaction. Once a transaction has been split it can't be split again.    In order to re-split a transaction, it must first be un-split. This can be done by calling the Delete Split Transactions endpoint. Calling this endpoint will delete the existing child transactions and update the parent transaction's `has_been_split` field to false. You can then re-split the parent transaction by calling Create Split Transaction again.

```php
function createSplitTransactionsbyAccount(
    string $userIdentifier,
    string $memberIdentifier,
    string $accountIdentifier,
    string $transactionIdentifier,
    string $acceptVersion,
    ?SplitTransactionRequestBody $body = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `accountIdentifier` | `string` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `transactionIdentifier` | `string` | Template, Required | Use either the transaction `id` you defined or the MX-defined transaction `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`?SplitTransactionRequestBody`](../../doc/models/split-transaction-request-body.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SplitTransactionsResponseBody`](../../doc/models/split-transactions-response-body.md).

## Example Usage

```php
$userIdentifier = 'user_identifier6';

$memberIdentifier = 'member_identifier8';

$accountIdentifier = 'account_identifier0';

$transactionIdentifier = 'transaction_identifier0';

$acceptVersion = 'v20250224';

$body = SplitTransactionRequestBodyBuilder::init(
    SplitTransactionRequestBuilder::init(
        61.11
    )
        ->description('Chevron Gas')
        ->categoryGuid('CAT-b6d61a19-30a7-e852-2703-bdfb4072289e')
        ->memo('Chips and Soda')
        ->build()
)->build();

$transactionsApi = $client->getTransactionsApi();
$apiResponse = $transactionsApi->createSplitTransactionsbyAccount(
    $userIdentifier,
    $memberIdentifier,
    $accountIdentifier,
    $transactionIdentifier,
    $acceptVersion,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SplitTransactionsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

