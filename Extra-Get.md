[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Extra](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Extra) \ Get

### Purpose
Retrieves an extra by Id

### Basic Usage:
```php
$rezdyApi->extra->get($extraId);
```

### Required Parameters
* **integer**: $extraId

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\Extra;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$extraId = 123456;

// Send the request to the API
$response = $rezdyAPI->extra->get($extraId);

// View the response
echo $response;
```