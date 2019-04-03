[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Categories](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Categories) \ Get

### Purpose
Load an existing category by Id

### Basic Usage:
```php
$rezdyApi->categories->get($categoryId);
```

### Required Parameters
* **integer**: $categoryId

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* object: [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$categoryId = 123456;

// Send the request to the API
$response = $rezdyAPI->categories->get($categoryId);

// View the Response
echo $response;
```