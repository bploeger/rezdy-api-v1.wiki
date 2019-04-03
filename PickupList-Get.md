[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [PickupList](https://github.com/bploeger/rezdy-api-v1/wiki/Services-PickupList) \ Get

### Purpose
Retrieves a pickup list.

### Basic Usage:
```php
$rezdyApi->pickupList->get($pickupListId);
```

### Required Parameters
* **integer**: $pickupListId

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

$pickupListId = 1234;

// Send the PickupList request to the API
$response = $rezdyAPI->pickupList->get($pickupListId);

// View the response
echo $response;
```