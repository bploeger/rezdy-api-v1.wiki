[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Vouchers](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Vouchers) \ Search

### Purpose
Search vouchers in your account

### Basic Usage:
```php
$rezdyApi->vouchers->search($request);
```

### Required Parameters
* none

### Optional Parameters
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch): $request

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\SimpleSearch**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SimpleSearch)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$searchParams = [
   'search' => '123',
   'limit' => 25,
   'offset' => 0,

$search = new SimpleSearch($searchParams);

// Send the request to the API
$response = $rezdyApi->vouchers->search($search);

// View the response
echo $response;
```