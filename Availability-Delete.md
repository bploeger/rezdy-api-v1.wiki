[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Availability](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Availability) \ Delete

### Purpose
Delete a single session.

### Basic Usage:
```php
$rezdyApi->availability->update($request);
```

### Required Parameters
* integer: $sessionId  - The availability sessionId 

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* object: [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\SessionUpdate;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

// Internal Rezdy Session ID
$sessionID = 113576769; 

// Send the delete request to the API
$response = $rezdyAPI->availability->delete($sessionID);

// View the Response
echo $response;
```