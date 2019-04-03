[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Rates](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Rates) \ RemoveProduct

### Purpose
Removes a product from the specified rate

### Basic Usage:
```php
$rezdyApi->rates->removeProduct($rateId, $productCode);
```

### Required Parameters
* **integer**: $rateId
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

$rateId = 12345;

$productCode = 'P12345';

// Send the request to the API
$response = $rezdyAPI->rates->removeProduct($rateId, $productCode);

// View the response
echo $response;
```