[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Resources](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Resources) \ List

### Purpose
Retrieve all supplier resources. 

NOTE: _Paging using limit and offset is applied to the result list._

### Basic Usage:
```php
$rezdyApi->resources->list($request);
```

### Required Parameters
* none

### Optional Parameters
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch): $request

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\SimpleSearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams = [
   'limit' = 10,
   'offset' = 2 ];

$search = new SimpleSearch($searchParams);

// Send the request to the API
$response = $rezdyAPI->resources->list($search);

// View the response
echo $response;
```