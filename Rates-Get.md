[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Rates](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Rates) \ Get

### Purpose
Retrieves a rate based on its ID

### Basic Usage:
```php
$rezdyApi->rates->get($rateId);
```

### Required Parameters
* **integer**: $rateId

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$rateId = 12345;

// Send the request to the API
$response = $rezdyAPI->rates->get($rateId);

// View the response
echo $response;
```