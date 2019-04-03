[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Products](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Products) \ GetPickups

### Purpose
Gets a list of pickup locations configured for this product.

### Basic Usage:
```php
$rezdyApi->products->searchMarketplace($productCode, $request);
```

### Required Parameters
* **string**: $productCode

### Optional Parameters
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch): $request

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\SimpleSearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$productCode = 'P12345';

$searchParams = [ 
   'limit' => 100,
   'offset' => 0 ];

// Create the SimpleSearch request
$search = new SimpleSearch($searchParams);  

// Send the request to the API
$response = $rezdyAPI->products->getPickups($productCode, $search);

// View the response
echo $response;
```