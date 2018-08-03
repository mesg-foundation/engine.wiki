The following code is a language agnostic API that MESG Service Libraries should respect as much as possible.

Language specific habits **should** be respected but as long as the philosophy of this API stay the same.

## Version 1.0

### Definition
```go
TO DO
```

### Example of implementation

#### TypeScript

```typescript
import { Service, Task, Execution, Output, Taskable, TaskKey } from "mesg-service"

function main() {
  // Init the service
  const service = new Service()

  // Register task
  service.task('__TASK_KEY_1__', function (inputs: [key:string]Any, outputs [key:string]:Output, execution: Execution) {
    outputs.__OUTPUT_KEY__(__OUTPUT_DATA__)
  })
  service.task('__TASK_KEY_2__', ({ bar }, { success }) => success({'foo': bar + 'foo'}))

  // Start to listen task's executions
  service.listen()

  // Listen also accept an Object of tasks
  service.listen({
    '__TASK_KEY_1__': function (inputs: [key:string]Any, outputs [key:string]:Output, execution: Execution) {
      outputs.__OUTPUT_KEY__(__OUTPUT_DATA__)
    },
    '__TASK_KEY_2__': ({ bar }, { success }) => success({'foo': bar + 'foo'})
  })

  // Emit an event
  service.emit(__EVENT_KEY__, __EVENT_DATA__)

  // Close all connection to Core
  service.close()
}
```

#### Go

```go
import (
	mesg "mesg-foundation/go-service"
)

func main() {
  // Init the service
  service, err := mesg.New()

  // Register task
  err := service.Task("__TASK_KEY_1__", func(execution *mesg.Execution) (outputKey mesg.OutputKey, outputData mesg.OutputData) {
    var inputData InputData
    execution.Data(&inputData)
    return "__OUTPUT_KEY__", &OutputData{
      Foo: inputData.Bar + "foo",
    }
  })

  // Start to listen task's executions
  err := service.Listen()

  // Emit an event
  err := service.Emit("__EVENT_KEY__", &eventData{ Foo: "Bar" })

// Close all connection to Core
  service.Close()
}
```
