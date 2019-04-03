[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Resources](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Resources) \ RemoveSessionResources

### Purpose
Removes the resource from the session.

### Basic Usage:
```php
$rezdyApi->resources->removeSessionResources($resourceId, $sessionId);
```

### Required Parameters
* **integer**: $resourceId
* **integer**: $sessionId

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$resourceId = 1234;

$sessionId = 12345678;

// Send the request to the API
$response = $rezdyApi->resources->removeSessionResources($resourceId, $sessionId);

// View the response
echo $response;
```