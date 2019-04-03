[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Extra](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Extra) \ Create

### Purpose
Creates a new extra

### Basic Usage:
```php
$rezdyApi->extra->create($request);
```

### Required Parameters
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

$extraParams = [ 
   'description'=> 'Extra Description',
   'extraPriceType' => 'ANY', 
   'name' => 'Extra',
   'price' => 1.00 ];

// Create an Extra request
$extra = new Extra($extraParams); 

// Send the Extra request to the API
$response = $rezdyAPI->extra->create($extra);

// View the response
echo $response;
```