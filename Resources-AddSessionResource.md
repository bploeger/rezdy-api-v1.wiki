[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Resources](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Resources) \ AddSessionResource

### Purpose
Add the resource to the session.

### Basic Usage:
```php
$rezdyApi->resources->addSessionResource($resourceId, $sessionId, $resourceOrder);
```

### Required Parameters
* **integer**: $resourceId
* **integer**: $sessionId

### Optional Parameters
* **integer**: $resourceOrder

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$resourceId = 123456,

$sessionID = 123456789;

// Send the request to the API
$response = $rezdyAPI->resources->addSessionResource($resourceId, $sessionId);

// View the response
echo $response;
```