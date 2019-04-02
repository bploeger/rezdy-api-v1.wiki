Creates a new session - creates availability for a specific start time. 

Note: _Sessions can be created only for INVENTORY mode products._

### Basic Usage:
```php
$rezdyApi->availability->create($request);
```

### Required Parameters
object: **Rezdy\Requests\SessionCreate**

### Optional Parameters
none

### Returns
object: **Rezdy\Responses\ResponseStandard**

### Throws
object: **Rezdy\Requests\SessionCreate** with errors

### Example
```php
$rezdyApi->availability->create($request);
```