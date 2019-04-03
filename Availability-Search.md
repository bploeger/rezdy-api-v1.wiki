[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Availability](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Availability) \ Search

### Purpose
Load availability information for a specific date range.

Note: _This will return a list of sessions, including their availability and pricing details.  Pricing in the session can be different than the pricing of the products, in a case when a supplier overrides a price for a specific session or a ticket type.  Since Rezdy introduced shared availability option for products, the product sessions can contain price overrides for all of the products, which share the sessions. Therefore it is necessary to filer only the price options matching the chosen product code on the client side, when processing /availability service responses._

### Basic Usage:
```php
$rezdyApi->availability->search($request);
```

### Required Parameters
* object: [**Rezdy\Requests\SessionSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionSearch) $request

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws (with errors)
* object: [**Rezdy\Requests\SessionSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\SessionSearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

// Create the array of session search parameters 
$searchParams = [  
   'productCode'     => ['P12345', 'P67890'],  
   'startTimeLocal'  => '2019-03-26 00:00:00',
   'endTimeLocal'    => '2019-03-26 23:59:59'];

// Create the Session Search Request
$search = new SessionSearch($searchParams);

// Send the request to the API
$response = $rezdyAPI->availability->search($search);

// View the Response
echo $response;
```