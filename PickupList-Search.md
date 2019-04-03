[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [PickupList](https://github.com/bploeger/rezdy-api-v1/wiki/Services-PickupList) \ Search

### Purpose
Searches pickup lists.

NOTE: _To retrieve all pick up lists, omit the searchString parameter_

### Basic Usage:
```php
$rezdyApi->pickupList->search($searchString);
```

### Required Parameters
* none

### Optional Parameters
* **string**: $searchString

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchString = 'Hotels';

// Send the request to the API
$response = $rezdyAPI->pickupList->search($searchString);

// View the response
echo $response;
```