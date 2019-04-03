[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Manifest](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Manifest) \ RemoveOrderItemCheckIn

### Purpose
Remove order item check-in. 

### Basic Usage:
```php
$rezdyApi->manifest->removeOrderItemCheckIn($request);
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
   'orderNumber' => '123456',
   'productCode' => 'P12345',
   'startTimeLocal' => '2019-03-27 17:00:00' ];    

// Create the Manifest Request
$manifest = new ManifestRequest($manifestOptions);

// Send the Manifest request to the API
$response = $rezdyAPI->manifest->removeOrderItemCheckIn($manifest);

// View the Response
echo $response;
```