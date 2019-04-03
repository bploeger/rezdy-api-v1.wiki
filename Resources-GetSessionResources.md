[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Resources](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Resources) \ GetSessionResources

### Purpose
Retrieve resources assigned to the session. 

NOTE: _Session has to be specified either by sessionId or by productCode and startTime (or startTimeLocal)._

### Basic Usage:
```php
$rezdyApi->resources->getSessionResources($request);
```

### Required Parameters
* [**Rezdy\Requests\SessionResourceSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionResourceSearch): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws
* [**Rezdy\Requests\SessionResourceSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionResourceSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\SessionResourceSearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams = [
   'productCode' => 'P12345',
   'startTimeLocal' => '2019-04-01 00:00:00',
   'endTimeLocal' => '2019-04-07 00:00:00' ];

$search = new SessionResourceSearch($searchParams);

// Send the request to the API
$response = $rezdyAPI->resources->getSessionResources($search);

// View the response
echo $response;
```