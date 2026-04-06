# Rewards

```php
$rewardsApi = $client->getRewardsApi();
```

## Class Name

`RewardsApi`

## Methods

* [Fetch Rewards](../../doc/controllers/rewards.md#fetch-rewards)
* [List Rewards](../../doc/controllers/rewards.md#list-rewards)
* [Read Rewards](../../doc/controllers/rewards.md#read-rewards)
* [Credit Card](../../doc/controllers/rewards.md#credit-card)


# Fetch Rewards

Calling this endpoint initiates an aggregation-type event which will gather the member's rewards information, as well as account and transaction information. Rewards data is also gathered with daily background aggregations. Member and Rewards guids are defined by MX.

```php
function fetchRewards(string $acceptVersion, string $userIdentifier, string $memberIdentifier): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$memberIdentifier = 'member_identifier8';

$rewardsApi = $client->getRewardsApi();
$apiResponse = $rewardsApi->fetchRewards(
    $acceptVersion,
    $userIdentifier,
    $memberIdentifier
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


# List Rewards

Use this endpoint to list all the `rewards` associated with a specified `member`. Member guids are defined by MX.

```php
function listRewards(string $acceptVersion, string $userGuid, string $memberGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RewardsResponseBody`](../../doc/models/rewards-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$rewardsApi = $client->getRewardsApi();
$apiResponse = $rewardsApi->listRewards(
    $acceptVersion,
    $userGuid,
    $memberGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RewardsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Read Rewards

Use this endpoint to read a specific `reward` based on its unique GUID. Member and Rewards guids are defined by MX.

```php
function readRewards(
    string $acceptVersion,
    string $userGuid,
    string $memberGuid,
    string $rewardGuid
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `rewardGuid` | `string` | Template, Required | The unique identifier for the rewards. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RewardResponseBody`](../../doc/models/reward-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

$rewardGuid = 'RWD-fa7537f3-48aa-a683-a02a-b324322f54';

$rewardsApi = $client->getRewardsApi();
$apiResponse = $rewardsApi->readRewards(
    $acceptVersion,
    $userGuid,
    $memberGuid,
    $rewardGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RewardResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Credit Card

This endpoint returns the specified `credit_card_product` according to the unique GUID.

```php
function creditCard(string $acceptVersion, string $creditCardProductGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `creditCardProductGuid` | `string` | Template, Required | The required `credit_card_product_guid` can be found on the `account` object. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreditCardProductResponse`](../../doc/models/credit-card-product-response.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$creditCardProductGuid = 'credit_card_product_guid';

$rewardsApi = $client->getRewardsApi();
$apiResponse = $rewardsApi->creditCard(
    $acceptVersion,
    $creditCardProductGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreditCardProductResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

