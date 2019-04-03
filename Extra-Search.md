[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Extra](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Extra) \ Search

### Purpose
Searches for extras by name.

NOTE: _To retrieve all extras, omit the searchString parameter._

### Basic Usage:
```php
$rezdyApi->extra->delete($searchString);
```

### Required Parameters
* none

### Optional Parameters
* **string**: $searchString

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws (with errors)
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchString = 'Extra name';

// Send the request to the API
$response = $rezdyAPI->extra->search($searchString);

// View the response
echo $response;
```