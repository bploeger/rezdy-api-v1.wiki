[Responses](https://github.com/bploeger/rezdy-api-v1/wiki/Responses) \ ResponseStandard

Sets the basic functionality of a response

## Related Classes
Extends: none

## Additional Methods
### toRequest() 

**Purpose**
Converts the response into a request.  Only works for responses that can be converted into a 
* [Booking](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Booking).
* [SessionUpdate](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-SessionUpdate).
* [Customer](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Customer).
* [Extra](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Extra).
* [PickupList](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-PickupList).
* [Product](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-Product).

Any other response will create an [**EmptyRequest**](https://github.com/bploeger/rezdy-api-v1/wiki/Requests-EmptyRequests).