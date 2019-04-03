[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Extra](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Extra) \ Delete

### Purpose
Deletes an extra

### Basic Usage:
```php
$rezdyApi->extra->delete($extraId);
```

### Required Parameters
* **integer**: $extraId

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseNoData**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseNoData)

### Throws (with errors)
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$extraId = 123456;

// Send the request to the API
$response = $rezdyAPI->extra->delete($extraId);

// View the response
echo $response;
```