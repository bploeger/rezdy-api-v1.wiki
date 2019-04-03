[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Bookings](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Bookings) \ Quote

### Purpose
Get a quote for a booking.

NOTE: _Use this service to validate your Booking object before making the actual booking.  Business rules will be validated, and all amounts and totals will be populated.  It is not a Booking: It does not have any status or booking number. A Quote does not reserve any seats._

### Basic Usage:
```php
$rezdyApi->bookings->create($request);
```

### Required Parameters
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

$bookingParams = [	
   'comments' => 'Quoted From API',
   'internalNotes' => 'Quoted From API' ];
		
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

// Turn off customer notifications
$booking->set(['sendNotifications' => false]);  

// Send the Booking request to the API
$response = $rezdyAPI->bookings->quote($booking);

// View the response
echo $response;
```