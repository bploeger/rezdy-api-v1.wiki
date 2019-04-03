[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Categories](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Categories) \ AddProduct

### Purpose
Adds a product to an existing category. 

### Basic Usage:
```php
$rezdyApi->categories->addProduct($categoryId, $productCode);
```

### Required Parameters
* **integer**: $categoryId
* **string**: $productCode

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws (with errors)
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$categoryId = 123456;

$productCode = 'P12345';

// Send the request to the API
$response = $rezdyAPI->categories->addProduct($categoryId, $productCode);

// View the Response
echo $response;
```