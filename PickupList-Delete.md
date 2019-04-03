[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [PickupList](https://github.com/bploeger/rezdy-api-v1/wiki/Services-PickupList) \ Delete

### Purpose
Deletes a pickup list

### Basic Usage:
```php
$rezdyApi->pickupList->delete($pickupListId);
```

### Required Parameters
* **integer**: $pickupListId

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseNoData**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseNoData)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$pickupListId = 1234;

// Send the request to the API
$response = $rezdyAPI->pickupList->delete($pickupListId);

// View the response
echo $response;
```