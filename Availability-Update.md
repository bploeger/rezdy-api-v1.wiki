[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Availability](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Availability) \ Update

### Purpose
Update availability for a specific session.

### Basic Usage:
```php
$rezdyApi->availability->update($request);
```

### Required Parameters
* object: [**Rezdy\Requests\SessionUpdate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionUpdate) $request

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* object: [**Rezdy\Requests\SessionUpdate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionUpdate)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\SessionUpdate;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

// Create the array of session update parameters 
$sessionParams = [  
   'sessionId' => 113576769,
   'seats' => 500
];

// Create the Session Update Request
$session = new SessionUpdate($sessionParams);

// Send the request to the API
$response = $rezdyAPI->availability->update($session);

// View the Response
echo $response;
```