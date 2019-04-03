[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Categories](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Categories) \ RemoveProduct

### Purpose
Removes a product from an existing category

### Basic Usage:
```php
$rezdyApi->categories->removeProduct($categoryId, $productCode);
```

### Required Parameters
* integer: $categoryId
* string: $productCode

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws (with errors)
* object: [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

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