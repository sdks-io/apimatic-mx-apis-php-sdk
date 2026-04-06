
# Getting Started with MX Platform API

## Introduction

The MX Platform API is a powerful, fully-featured API designed to make aggregating and enhancing financial data easy and reliable. It can seamlessly connect your app or website to tens of thousands of financial institutions.

### What's Changed?

Several endpoints, headers, and fields changed in `v20250224`. For more on breaking changes, refer to our [versioning](/api-reference/platform-api/overview/versioning#v20250224) and [migration](/api-reference/platform-api/overview/migration) guides.

### Version Header

Versions are set in the `Accept-Version` header of API requests. Version numbers correspond with the date associated with that version.  The example below uses the version `v20250224`.

```
-H 'Accept: application/json'
-H 'Accept-Version: v20250224'
```

---


## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "sdksio/apimatic-mx-apis-sdk:0.0.1"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "sdksio/apimatic-mx-apis-sdk": "0.0.1"
}
```

You can also view the package at:
https://packagist.org/packages/sdksio/apimatic-mx-apis-sdk#0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `30` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| basicAuthCredentials | [`BasicAuthCredentials`](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```php
use MxPlatformApiLib\Logging\LoggingConfigurationBuilder;
use MxPlatformApiLib\Logging\RequestLoggingConfigurationBuilder;
use MxPlatformApiLib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use MxPlatformApiLib\Environment;
use MxPlatformApiLib\Authentication\BasicAuthCredentialsBuilder;
use MxPlatformApiLib\Authentication\BearerAuthCredentialsBuilder;
use MxPlatformApiLib\MxPlatformApiClientBuilder;

$client = MxPlatformApiClientBuilder::init()
    ->basicAuthCredentials(
        BasicAuthCredentialsBuilder::init(
            'Username',
            'Password'
        )
    )
    ->bearerAuthCredentials(
        BearerAuthCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |
| ENVIRONMENT2 | - |

## Authorization

This API uses the following authentication schemes.

* [`basicAuth (Basic Authentication)`](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/auth/basic-authentication.md)
* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Achreturn](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/achreturn.md)
* [Investmentholdings](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/investmentholdings.md)
* [Monthlycashflowprofile](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/monthlycashflowprofile.md)
* [Processortoken](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/processortoken.md)
* [Spendingplan](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/spendingplan.md)
* [Transactionrules](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/transactionrules.md)
* [Verifiablecredentials](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/verifiablecredentials.md)
* [Manageddata Deprecated](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/manageddata-deprecated.md)
* [Accounts](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/accounts.md)
* [Budgets](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/budgets.md)
* [Categories](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/categories.md)
* [Goals](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/goals.md)
* [Insights](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/insights.md)
* [Institutions](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/institutions.md)
* [Members](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/members.md)
* [Merchants](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/merchants.md)
* [Microdeposits](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/microdeposits.md)
* [Notifications](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/notifications.md)
* [Rewards](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/rewards.md)
* [Statements](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/statements.md)
* [Taggings](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/taggings.md)
* [Tags](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/tags.md)
* [Transactions](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/transactions.md)
* [Users](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/users.md)
* [Widgets](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/widgets.md)
* [Jobs](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/controllers/jobs.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-mx-apis-php-sdk/tree/0.0.1/doc/api-response.md)

