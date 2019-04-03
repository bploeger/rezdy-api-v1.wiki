[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Customers](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Customers) \ Create

### Purpose
Create a new customer  

### Basic Usage:
```php
$rezdyApi->customers->create($request);
```

### Required Parameters
* [**Rezdy\Requests\Customer**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Customer): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws (with errors)
* [**Rezdy\Requests\Customer**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Customer)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\Customer;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$customerParams = [
   'firstName' => 'John',
   'lastName' => 'Doe',
   'email'=> 'john.doe@email.com' ];

// Create a Customer request
$customer = new Customer($customerParams); 

// Send the Customer request to the API
$response = $rezdyAPI->customers->create($customer);

// View the response
echo $response;
```