[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Bookings](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Bookings) \ Get

### Purpose
Load an existing booking by Order Number.

### Basic Usage:
```php
$rezdyApi->bookings->get($orderNumber);
```

### Required Parameters
* string: $orderNumber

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

// IMPORTANT! The order number must be passed as a string.
$orderNumber = '123456';

// Send the request to the API
$response = $rezdyAPI->bookings->get($orderNumber);

// View the response
echo $response;
```