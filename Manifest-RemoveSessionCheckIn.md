[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Manifest](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Manifest) \ RemoveSessionCheckIn

### Purpose
Remove Check-in / No show flag from everyone in the whole session.

Note: _The session is identified by product code and start time (or start time local).  Only available for the supplier API._

### Basic Usage:
```php
$rezdyApi->manifest->checkInSession($request);
```

### Required Parameters
* [**Rezdy\Requests\Manifest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Manifest): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseNoData**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseNoData)

### Throws (with errors)
* [**Rezdy\Requests\Manifest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Manifest)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\Manifest;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

// Set the array of manifest parameters 
$manifestOptions = [
   'productCode' => 'P12345',
   'startTimeLocal' => '2019-03-27 17:00:00' ];    

// Create the Manifest Request
$manifest = new ManifestRequest($manifestOptions);

// Send the Manifest request to the API
$response = $rezdyAPI->manifest->removeSessionCheckIn($manifest);

// View the Response
echo $response;
```