[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [RezdyConnect](https://github.com/bploeger/rezdy-api-v1/wiki/Services-RezdyConnect) \ Remove

### Purpose
Deconfigure a product from RezdyConnect.

### Basic Usage:
```php
$rezdyApi->rezdyConnect->remove($productCode);
```

### Required Parameters
* **string**: $productCode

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

$productCode = "P12345";

// Send the request to the API
$response = $rezdyApi->rezdyConnect->remove($productCode);

// View the response
echo $response;
```