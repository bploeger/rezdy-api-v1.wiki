[Requests](https://github.com/bploeger/rezdy-api-v1/wiki/Requests) \ BaseRequest

Sets the basic functionality of a request

## Related Classes
Extends: none

## Required properties and their required datatype
* none

## Optional properties and their required datatype
* none

## Attachable Requests
* none

## Additional Methods
### attach($data) 

**Purpose**

Attaches a request to a current request

**Parameters**

$data - (object Request)

***

### set($data, $key) 

**Purpose**

Set a property on the request

**Parameters**

$data - (string or array)

$key - _optional_ (string)

***

### toJSON() 

**Purpose**

Returns the request in a JSON representation 

***

### toArray() 

**Purpose**

Returns the request as an array 

***

### viewErrors() 

**Purpose**

Returns errors as JSON string 

***

### wasSuccessful() 

**Purpose**

Returns true is the request was successful




