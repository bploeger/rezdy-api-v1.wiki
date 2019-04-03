[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Companies](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Companies) \ Get

### Purpose
Load an existing Company by it's alias in Rezdy.

### Basic Usage:
```php
$rezdyApi->companies->get($companyAlias);
```

### Required Parameters
* string: $companyAlias

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* object: [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$companyAlias = 'Some-Great-Company';

// Send the request to the API
$response = $rezdyAPI->companies->get($companyAlias);

// View the Response
echo $response;
```