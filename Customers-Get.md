[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Customers](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Customers) \ Get

### Purpose
Load an existing customer by Id   

### Basic Usage:
```php
$rezdyApi->customers->get($customerId);
```

### Required Parameters
* **integer**: $customerId

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$customerId = 123456789;

// Send the request to the API
$response = $rezdyAPI->customers->get($customerId);

// View the response
echo $response;
```