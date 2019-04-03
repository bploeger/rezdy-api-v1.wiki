[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Customers](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Customers) \ Delete

### Purpose
Delete a customer

### Basic Usage:
```php
$rezdyApi->customers->delete($customerId);
```

### Required Parameters
* **string**: $customerId

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseNoData**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseNoData)

### Throws (with errors)
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

//IMPORTANT!  Customer ID must be passed as a string.
$customerId = '123456789';

// Send the request to the API
$response = $rezdyAPI->customers->delete($customerId);

// View the response
echo $response;
```