[Requests](https://github.com/bploeger/rezdy-api-v1/wiki/Requests) \ Product

## Related Classes
Extends: [**Rezdy\Requests\BaseRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-BaseRequest) 

## Required properties and their required datatype
* **description** (string)
* **durationMinutes** (integer)
* **name** (string)
* **productType** ([PRODUCT-TYPES](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-ProductTypes))
* **shortDescription** (string)

## Optional properties and their required datatype
* **additionalInformation** (string)
* **advertisedPrice** (float)
* **bookingMode** ([BOOKING-MODES](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-BookingModes))
* **charter** (boolean)
* **confirmMode** ([CONFIRM-MODES](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-ConfirmModes))
* **confirmModeMinParticipants** (integer)
* **internalCode** (string)
* **languages** (array-of-strings)
* **minimumNoticeMinutes** (integer)
* **pickupId** (integer)
* **quantityRequired** (boolean)
* **quantityRequiredMax** (integer)
* **quantityRequiredMin** (integer)
* **terms** (string)
* **unitLabel** (string)
* **unitLabelPlural** (string)
* **xeroAccount** (string)

## Attachable Requests
* [**Rezdy\Requests\Extra**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Extra) 
* [**Rezdy\Requests\Objects\Field**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-Field) 
* [**Rezdy\Requests\Objects\LocationAddress**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-LocationAddress) 
* [**Rezdy\Requests\Objects\PriceOption**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Objects-PriceOption) 

## Additional Methods
* none