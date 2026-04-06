# Jobs

```php
$jobsApi = $client->getJobsApi();
```

## Class Name

`JobsApi`


# Read Job

Use this endpoint to read the attributes of a specific job.
:::warning
New implementations shouldn't use this endpoint. It is maintained for compatibility with our Nexus API only.
:::

```php
function readJob(string $acceptVersion, string $userIdentifier, string $jobGuid): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `jobGuid` | `string` | Template, Required | The unique identifier for the job. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`JobResponseBody`](../../doc/models/job-response-body.md).

## Example Usage

```php
$acceptVersion = 'v20250224';

$userIdentifier = 'user_identifier6';

$jobGuid = 'job_guid6';

$jobsApi = $client->getJobsApi();
$apiResponse = $jobsApi->readJob(
    $acceptVersion,
    $userIdentifier,
    $jobGuid
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'JobResponseBody:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

