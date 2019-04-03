[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Bookings](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Bookings) \ Search

### Purpose
Search bookings in the account.

### Basic Usage:
```php
$rezdyApi->bookings->search($request);
```

### Required Parameters
* object: [**Rezdy\Requests\BookingSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-BookingSearch) $request

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws (with errors)
* object: [**Rezdy\Requests\BookingSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-BookingSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\BookingSearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams =	[
   'orderStatus' => 'CONFIRMED',
   'productCode' => [ 'PA7WDT', 'PSSXXX' ],
   'minTourStartTime' => '2019-03-26 00:00:00',
   'maxTourStartTime' => '2019-03-27 23:59:59' ];

// Create the Booking Search Request
$search = new BookingSearch($searchParams);

// Send the Booking request to the API
$response = $rezdyAPI->bookings->search($search);

// View the response
echo $response;
```