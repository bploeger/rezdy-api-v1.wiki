[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Customers](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Customers) \ Search

### Purpose
Search customers in the account

### Basic Usage:
```php
$rezdyApi->customers->search($request);
```

### Required Parameters
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseList**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseList)

### Throws (with errors)
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\SimpleSearch;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams = [
   'search' => 'Smith' ];

// Create a SimpleSearch request
$search = new Customer($searchParams); 

// Send the Customer request to the API
$response = $rezdyAPI->customers->search($search);

// View the response
echo $response;
```