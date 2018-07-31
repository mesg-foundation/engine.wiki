The following code is a language agnostic API that MESG Service Libraries should respect as much as possible.

Language specific habits **should** be respected but as long as the philosophy of this API stay the same.

## Version 1.0

### Example of implementation

#### JS
```js
const service = require('mesg-service')()
```

#### Go

```go
import (
	mesg "mesg-foundation/go-service"
)

service, err := mesg.New()
```

### Definition
```go
```