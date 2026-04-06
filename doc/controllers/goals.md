# Goals

Use these endpoints to create and manage goals for a `user`. You can also reposition goals to adjust their priority levels.

Every goal has a track type and a meta type.

The [track type](docs.mx.com/api-reference/platform-api/reference/goals/#goal-track-type) is the overall classification of the goal (debt, savings, retirement, or emergency fund) while the [meta type](docs.mx.com/api-reference/platform-api/reference/goals/#goal-meta-type) is the specific classification (like college, house, vacation, and so on).

```php
$goalsApi = $client->getGoalsApi();
```

## Class Name

`GoalsApi`

## Methods

* [Create Goal](../../doc/controllers/goals.md#create-goal)
* [List Goals](../../doc/controllers/goals.md#list-goals)
* [Delete Goal](../../doc/controllers/goals.md#delete-goal)
* [Read Goal](../../doc/controllers/goals.md#read-goal)
* [Update Goal](../../doc/controllers/goals.md#update-goal)
* [Reposition Goals](../../doc/controllers/goals.md#reposition-goals)


# Create Goal

Create a goal. This endpoint accepts the optional `MX-Skip-Webhook` header and `skip_webhook` parameter.

```php
function createGoal(string $acceptVersion, string $userGuid, GoalRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`GoalRequestBody`](../../doc/models/goal-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GoalResponseBody`](../../doc/models/goal-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = GoalRequestBodyBuilder::init()->build();

$goalsApi = $client->getGoalsApi();
$apiResponse = $goalsApi->createGoal(
    $acceptVersion,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GoalResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# List Goals

List all goals a user can set.

```php
function listGoals(
    string $acceptVersion,
    string $accept,
    string $userGuid,
    ?int $page = null,
    ?int $recordsPerPage = null
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `?int` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `?int` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GoalsResponseBody`](../../doc/models/goals-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$accept = 'application/json';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$page = 1;

$recordsPerPage = 10;

$goalsApi = $client->getGoalsApi();
$apiResponse = $goalsApi->listGoals(
    $acceptVersion,
    $accept,
    $userGuid,
    $page,
    $recordsPerPage
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GoalsResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Goal

Delete a goal.

```php
function deleteGoal(string $goalGuid, string $userGuid, string $acceptVersion, string $accept): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `goalGuid` | `string` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$goalGuid = 'goal_guid8';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$acceptVersion = 'v20250224';

$accept = 'application/json';

$goalsApi = $client->getGoalsApi();
$apiResponse = $goalsApi->deleteGoal(
    $goalGuid,
    $userGuid,
    $acceptVersion,
    $accept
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


# Read Goal

Read a specific goal.

```php
function readGoal(string $acceptVersion, string $goalGuid, string $userGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `goalGuid` | `string` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GoalResponseBody`](../../doc/models/goal-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$goalGuid = 'goal_guid8';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$goalsApi = $client->getGoalsApi();
$apiResponse = $goalsApi->readGoal(
    $acceptVersion,
    $goalGuid,
    $userGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GoalResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Goal

This endpoint updates a specific goal.

```php
function updateGoal(
    string $acceptVersion,
    string $goalGuid,
    string $userGuid,
    UpdateGoalRequestBody $body
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `goalGuid` | `string` | Template, Required | The unique identifier for a goal. Defined by MX. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`UpdateGoalRequestBody`](../../doc/models/update-goal-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GoalResponseBody`](../../doc/models/goal-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$goalGuid = 'goal_guid8';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = UpdateGoalRequestBodyBuilder::init()->build();

$goalsApi = $client->getGoalsApi();
$apiResponse = $goalsApi->updateGoal(
    $acceptVersion,
    $goalGuid,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GoalResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Reposition Goals

This endpoint repositions goal priority levels. If one goal is set to a lower priority, then any other goals need to be adjusted accordingly.

```php
function repositionGoals(string $acceptVersion, string $userGuid, RepositionRequestBody $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`RepositionRequestBody`](../../doc/models/reposition-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RepositionResponseBody`](../../doc/models/reposition-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

$body = RepositionRequestBodyBuilder::init()->build();

$goalsApi = $client->getGoalsApi();
$apiResponse = $goalsApi->repositionGoals(
    $acceptVersion,
    $userGuid,
    $body
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RepositionResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

