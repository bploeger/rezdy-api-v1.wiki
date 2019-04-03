[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [RezdyConnect](https://github.com/bploeger/rezdy-api-v1/wiki/Services-RezdyConnect) \ Update

### Purpose
Configure a product for RezdyConnect, or update a product RezdyConnect settings.

### Basic Usage:
```php
$rezdyApi->rezdyConnect->update($productCode, $skipEndpointsValidation);
```

### Required Parameters
* **string**: $productCode

### Optional Parameters
* **boolean**: $skipEndpointsValidation

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$productCode = "P12345";

$skip = false;

// Send the request to the API
$response = $rezdyApi->rezdyConnect->update($productCode, $skip);

// View the response
echo $response;
```