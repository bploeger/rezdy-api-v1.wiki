[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Extra](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Extra) \ Update

### Purpose
Updates an extra.

NOTE: _The extra ID can change when updating it, since there are business rules to protect the Order and Product consistency._

### Basic Usage:
```php
$rezdyApi->extra->create($request);
```

### Required Parameters
* **integer**: $extraId
* [**Rezdy\Requests\Extra**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Extra): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* [**Rezdy\Requests\Extra**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Extra)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\Extra;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$extraId = 123456;

$extraParams = [ 
   'description'=> 'Extra Description',
   'extraPriceType' => 'ANY', 
   'name' => 'Extra',
   'price' => 1.00 ];

// Create an Extra request
$extra = new Extra($extraParams); 

// Send the Extra request to the API
$response = $rezdyAPI->extra->update($extraId, $extra);

// View the response
echo $response;
```