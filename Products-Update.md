[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Products](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Products) \ Update

### Purpose
Updates a product.

### Basic Usage:
```php
$rezdyApi->products->update($productCode, $request);
```

### Required Parameters
* **string**: $productCode
* [**Rezdy\Requests\ProductUpdate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-ProductUpdate): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\ProductUpdate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-ProductUpdate)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\ProductUpdate;
use Rezdy\Requests\Objects\PriceOption;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$productCode = 'P12345';

$productParams = [
   'name' => 'Product Updated From API',
   'advertisedPrice' => 89.95 ];

// Create the Product request
$product = new Product($productParams);  

// Send the ProductUpdate request to the API
$response = $rezdyAPI->products->update($productCode, $product);

// View the response
echo $response;
```