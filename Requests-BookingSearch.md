[Requests](https://github.com/bploeger/rezdy-api-v1/wiki/Requests) \ BookingSearch

Sets the basic functionality of a request

## Related Classes
Extends: [**Rezdy\Requests\BaseRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-BaseRequest)

## Required properties and their required datatype
* none

## Optional properties and their required datatype
* **orderStatus** ([STATUSES](https://github.com/bploeger/rezdy-api-v1/wiki/ENUM-STATUSES))
* **search** (string)
* **productCode** (string-or-array)
* **minTourStartTime** (date-time)
* **maxTourStartTime** (date-time)
* **updatedSince** (date-time)
* **minDateCreated** (date-time)
* **maxDateCreated** (date-time)
* **limit** (integer)
* **offset** (integer)


## Attachable Requests
* none

## Additional Methods
* none