[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Categories](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Categories) \ Search

### Purpose
Load all categories matching a search request

Note: _If the search string is empty, all categories will be returned.  This will only return categories belonging to the company doing the request._

### Basic Usage:
```php
$rezdyApi->categories->search($request);
```

### Required Parameters
* object: [**Rezdy\Requests\CategorySearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-CategorySearch) $request

### Optional Parameters
* none

### Returns
* object: [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws (with errors)
* object: [**Rezdy\Requests\CategorySearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-CategorySearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\CategorySearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

// Create the array of category search parameters 
$searchParams = [ 'search' => 'Other' ];

// Create the CategorySearch request
$search = new CategorySearch($searchParams);

// Send the CategorySearch request to the API
$response = $rezdyAPI->categories->search($search);

// View the Response
echo $response;
```