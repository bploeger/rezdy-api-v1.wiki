[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Resources](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Resources) \ GetResourceSessions

### Purpose
Retrieves all sessions for the specified resource within the start/end datetime range.

NOTE: _Paging using limit and offset is applied to the result list._

### Basic Usage:
```php
$rezdyApi->resources->getResourceSessions($resourceId, $request);
```

### Required Parameters
* **integer**: $resourceId

### Optional Parameters
* [**Rezdy\Requests\ResourceSessionSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-ResourceSessionSearch): $request

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\ResourceSessionSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-ResourceSessionSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\ResourceSessionSearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams = [
   'startTimeLocal' => '2019-04-01 00:00:00',
   'endTimeLocal' => '2019-04-02 00:00:00' ];

$search = new ResourceSessionSearch($searchParams);

// Send the request to the API
$response = $rezdyAPI->resources->getResourceSessions(21390, $search);

// View the response
echo $response;
```