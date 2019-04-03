[Services](https://github.com/bploeger/rezdy-api-v1/wiki/Services) \ [Vouchers](https://github.com/bploeger/rezdy-api-v1/wiki/Services-Vouchers) \ Get

### Purpose
Load an existing voucher by Voucher Code

### Basic Usage:
```php
$rezdyApi->vouchers->get($voucherCode);
```

### Required Parameters
* **string**: $voucherCode

### Optional Parameters
* none

### Returns
* [**Rezdy\Responses\ResponseStandard**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-ResponseStandard)

### Throws
* [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequest)

### Code Example
```php
use Rezdy\RezdyAPI;

// Initialize the API
$rezdyAPI = new RezdyAPI('your api key');

$voucherCode = "8512-1521";

// Send the request to the API
$response = $rezdyApi->vouchers->get($voucherCode);

// View the response
echo $response;
```