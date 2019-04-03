[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Products](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Products) \ SearchMarketplace

### Purpose
Load products from the Rezdy Marketplace.

NOTE: _Use this service when acting as an agent, to find products that are available for you to book._

### Basic Usage:
```php
$rezdyApi->products->searchMarketplace($request);
```

### Required Parameters
* [**Rezdy\Requests\MarketplaceSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-MarketplaceSearch): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws
* [**Rezdy\Requests\MarketplaceSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-MarketplaceSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\MarketplaceSearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams = [ 
   'latitude' => 39.8333,
   'longitude' => -98.5833,
   'minQuantity' => 1,
   'tags'=> ['SKILL_LEVEL:BEGINNER'] ];

// Create the MarketplaceSearch Request
$search = new MarketplaceSearch($searchParams);  

// Send the MarketplaceSearch request to the API
$response = $rezdyAPI->products->searchMarketplace($search);

// View the response
echo $response;
```