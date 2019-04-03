[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Availability](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Availability) \ Create

### Purpose
Creates a new session - creates availability for a specific start time. 

Note: _Sessions can be created only for INVENTORY mode products._

### Basic Usage:
```php
$rezdyApi->availability->create($request);
```

### Required Parameters
* object: [**Rezdy\Requests\SessionCreate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionCreate) $request

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* object: [**Rezdy\Requests\SessionCreate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionCreate)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\SessionCreate;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

// Set the array of session create parameters 
$sessionParams = [  
   'productCode'     => 'P12345', 
   'seats'           => '50',
   'allDay'          => false,
   'startTimeLocal'  => '2019-04-02 17:00:00'];         

// Create the Session Create Request
$session = new SessionCreate($sessionParams);

// Send the request to the API
$response = $rezdyAPI->availability->create($session);

// View the Response
echo $response;
```