[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Rates](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Rates) \ AddProduct

### Purpose
Adds a product to the specified rate

### Basic Usage:
```php
$rezdyApi->rates->addProduct($rateId, $productCode, $request);
```

### Required Parameters
* **integer**: $rateId
* **string**: $productCode
* [**Rezdy\Requests\ProductRate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-ProductRate): $request

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\ProductRate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-ProductRate)

### Code Example
```php
use Rezdy\RezdyAPI;
use Rezdy\Requests\ProductRate;
use Rezdy\Requests\Objects\NetRate;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$rateId = 12345;

$productCode = 'P12345';

$productRateParams = [	
   'commissionType' => 'NET_RATE' ];

$netRateParams = [
   'netPrice' => 30.00,
   'priceOptionLabel' => 'Net Rate' ];

// Create a ProductRate request
$productRate = new ProductRate($productRateParams);

// Create a NetRate request
$netRate = new NetRate($netRateParams);

Attach the NetRate request to the ProductRate request
$productRate->attach($netRate);

// Send the request to the API
$response = $rezdyAPI->rates->addProduct($rateId, $productCode, $productRate);

// View the response
echo $response;
```