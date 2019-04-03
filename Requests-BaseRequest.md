# BaseRequest
## Purpose
Sets the basic functionality of a request

## Related Classes
Extends: none
Implements: none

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

$data - _required_ (object Request)
### set($data, $key) 

**Purpose**

Set a property on the request

**Parameters**

$data - _required_ (string or array)

$key - optional (string)

### toJSON() 

**Purpose**

Returns the request in a JSON representation 

### toArray() 

**Purpose**

Returns the request as an array 

### viewErrors() 

**Purpose**

Returns errors as JSON string 






