[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Categories](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Categories) \ List

### Purpose
Load all products within a category.

### Basic Usage:
```php
$rezdyApi->categories->list($categoryId, $optionalSettings);
```

### Required Parameters
* integer: $categoryId

### Optional Parameters
* array: $optionalSettings

### Returns
* object: [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws (with errors)
* object: [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

// The Category Id to search
$categoryId = 123456;

// Set search options
$options = [ 'limit' => 25 ];

// Send the request to the API
$response = $rezdyAPI->categories->list($categoryId, $options);

// View the Response
echo $response;
```