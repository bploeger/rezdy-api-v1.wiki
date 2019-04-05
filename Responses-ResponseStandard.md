[Responses](https://github.com/bploeger/rezdy-api-v1/wiki/Responses) \ ResponseStandard

Sets the basic functionality of a response

## Related Classes
Extends: [**Rezdy\Responses\BaseRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Responses-BaseRequest)

## Additional Methods
### toRequest() 

**Purpose**
Converts the response into a request.  Only works for responses that can be converted into an instance of one of the following:

* [**Rezdy\Requests\Booking**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Booking)
* [**Rezdy\Requests\SessionUpdate**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionUpdate)
* [**Rezdy\Requests\Customer**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Customer)
* [**Rezdy\Requests\Extra**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Extra)
* [**Rezdy\Requests\PickupList**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-PickupList)
* [**Rezdy\Requests\Product**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Product)

Any other response will create an instance of [**Rezdy\Requests\EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequests).