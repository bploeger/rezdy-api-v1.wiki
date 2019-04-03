[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Products](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Products) \ Search

### Purpose
Searches a product that matches a search request.

NOTE: _If the search string is empty, all your products will be returned.   Use this service when acting as a supplier, to load your own products. If you're acting as an agent, use the searchMarketplace function._

### Basic Usage:
```php
$rezdyApi->products->search($request);
```

### Required Parameters
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-ProductUpdate): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\ProductUpdate;
use Rezdy\Requests\Objects\PriceOption;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams = [ 
   'search' => 'Trip',
   'limit' => 100,
   'offset'   => 0 ];

// Create the SimpleSearch Request
$search = new SimpleSearch($searchParams);  

// Send the SimpleSearch request to the API
$response = $rezdyAPI->products->search($search);

// View the response
echo $response;
```