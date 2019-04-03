[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Products](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Products) \ Delete

### Purpose
Deletes a product.

### Basic Usage:
```php
$rezdyApi->products->delete($productCode);
```

### Required Parameters
* **string**: $productCode

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseNoData**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseNoData)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$productCode = 'P12345';

// Send the request to the API
$response = $rezdyAPI->products->delete($productCode);

// View the response
echo $response;
```