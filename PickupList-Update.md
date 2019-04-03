[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [PickupList](https://github.com/bploeger/rezdy-api-v1/wiki/Services-PickupList) \ Update

### Purpose
Updates a pickup list.

NOTE: _This service should not be used for partial updates. A full pickup list object with the desired pick up locations should be passed as input._

### Basic Usage:
```php
$rezdyApi->pickupList->update($pickupListId, $request);
```

### Required Parameters
* **integer**: $pickupListId
* [**Rezdy\Requests\PickupList**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-PickupList): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* [**Rezdy\Requests\PickupList**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-PickupList)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\PickupList;
use Rezdy\Requests\Objects\PickupLocation;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$pickupListId = 1234;

$pickupParams = [
   'name' => 'Local Hotels',
   'otherLocationInstructions' => 'Honk horn in front of each location',
   'id' => $pickupListId ];

$locationParams = [
   'locationName' => 'The Plaza',
   'pickupInstructions' => 'Meet in lobby of the hotel',
   'minutesPrior' => 30,
   'address' => '768 5th Ave, New York, NY 10019'

// Create a PickupList request
$pickupList = new PickupList($pickupParams);

// Create a PickupLocation request
$pickupLocation = new PickupLocation($locationParams);

// Attach the PickupLocation request to the PickupList request
$pickupList->attach($pickuplocation);

// Send the PickupList request to the API
$response = $rezdyAPI->pickupList->update($pickupListId, $pickupList);

// View the response
echo $response;
```