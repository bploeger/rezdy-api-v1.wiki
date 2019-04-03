[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Bookings](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Bookings) \ Update

### Purpose
Updates an existing booking by Order Number.

Note: _This is not a partial update, a full booking object, as it was retrieved from the booking create or search services, has to be send back to the request payload._

### Basic Usage:
```php
$rezdyApi->bookings->get($orderNumber, $request);
```

### Required Parameters
* string: $orderNumber
* object: [**Rezdy\Requests\Booking**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Booking)

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* object: [**Rezdy\Requests\Booking**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Booking)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\Booking;
use Rezdy\Requests\Customer;
use Rezdy\Requests\Objects\BookingItem;
use Rezdy\Requests\Objects\BookingItemQuantity;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

// IMPORTANT! The order number must be passed as a string.
$orderNumber = '123456';



// Send the request to the API
$response = $rezdyAPI->bookings->update($orderNumber, $booking);

// View the response
echo $response;
```