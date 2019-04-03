[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Rates](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Rates) \ Search

### Purpose
Searches rates based on rate name and product code.

NOTE: _If rateName and productCode are not specified, then it will return all rates belonging to the supplier_

### Basic Usage:
```php
$rezdyApi->rates->search($queryParams);
```

### Required Parameters
* none

### Optional Parameters
* **array**: $queryParams

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams = [
   'productCode' => 'P12345' ];

// Send the request to the API
$response = $rezdyAPI->rates->search($searchParams);

// View the response
echo $response;
```