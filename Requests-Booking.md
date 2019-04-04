[Requests](https://github.com/bploeger/rezdy-api-v1/wiki/Requests) \ Booking

## Related Classes
Extends: [**Rezdy\Requests\BaseRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-BaseRequest) 

## Required properties and their required datatype
* none

## Optional properties and their required datatype
* **comments** (string) 	
* **commission** (float) 	
* **coupon** (string) 	
* **dateConfirmed** (datetime) 	
* **dateCreated** (datetime) 	
* **datePaid** (datetime) 	
* **dateReconciled** (datetime)
* **dateUpdated** (datetime)
* **internalNotes** (string) 
* **orderNumber** (string) 
* **paymentOption** ([ONLINE_PAYMENT_OPTIONS](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-OnlinePaymentOptions))
* **resellerAlias** (string) 
* **resellerComents** (string) 
* **resellerId** (integer) 
* **resellerName** (string) 
* **resellerReference** (string)
* **resellerSource** ([SOURCES](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-Sources))
* **sendNotifications** (boolean)
* **source** ([SOURCES](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-Sources))
* **sourceChannel** (string)
* **sourceReferrer** (string)
* **status** ([STATUSES](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-Statuses))
* **supplierAlias** (string)
* **supplierId** (integer) 
* **supplierName** (string)
* **surcharge** (float) 
* **totalAmount** (float) 
* **totalCurrency** ([CURRENCY_TYPE](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-CurrencyTypes))
* **totalDue** (float) 
* **totalPaid** (float) 

## Attachable Requests
* [Rezdy\Requests\Customer](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Customer)
* [Rezdy\Requests\Objects\BookingItem](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-BookingItem)
* [Rezdy\Requests\Objects\BookingPayment](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-BookingPayment)
* [Rezdy\Requests\Objects\BookingResellerUser](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-BookingResellerUser)
* [Rezdy\Requests\Objects\CreatedBy](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-CreatedBy)
* [Rezdy\Requests\Objects\CreditCard](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-CreditCard)
* [Rezdy\Requests\Objects\Field](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-Field)
* [Rezdy\Requests\Objects\Participant](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-Participant)

## Additional Methods
### addVoucher($data) 

**Purpose**

Adds a voucherCode to the booking.

**Parameters**

$data - (string)

***