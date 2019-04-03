[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Bookings](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Bookings) \ Update

### Purpose
Updates an existing booking by Order Number.

Note: _This is not a partial update, a full booking object, as it was retrieved from the booking [Create](https://github.com/bploeger/rezdy-api-v1/wiki/Bookings-Create) or [Search](https://github.com/bploeger/rezdy-api-v1/wiki/Bookings-Service) services, has to be send back to the request payload._

### Basic Usage:
```php
$rezdyApi->bookings->get($orderNumber, $request);
```

### Required Parameters
* string: $orderNumber
* object: [**Rezdy\Requests\Booking**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Booking) $request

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

$bookingParams = [	
   'comments' => 'Updated From API',
   'internalNotes' => 'Updated From API' ];
		
$customerParams =[
   'firstName' => 'John',
   'lastName' => 'Doe',
   'email' => 'john.doe@email.com' ];

$itemParams = [	
   'productCode' => 'P12345',
   'startTimeLocal' => '2019-03-27 17:00:00' ];

$quantityParams = [
   'optionLabel' => 'Quantity',
   'value' => 5 ];

// Create the Booking request
$booking = new Booking($bookingParams);  

// Create a Customer request
$customer = new Customer($customerParams); 

// Create a BookingItem request
$item = new BookingItem($itemParams); 

// Create the BookingItemQuantity request
$quantity = new BookingItemQuantity($quantityParams);  	   

// Attach the BookingItemQuantity request to the BookingItem request
$item->attach($quantity); 

// Attach the BookingItem request to the Booking request
$booking->attach($item); 

// Attach the Customer request to the Booking request
$booking->attach($customer);  

// Send the request to the API
$response = $rezdyAPI->bookings->update($orderNumber, $booking);

// View the response
echo $response;
```