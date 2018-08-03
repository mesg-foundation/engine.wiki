The following code is a language agnostic API that MESG Service Libraries should respect as much as possible.

Language specific habits **should** be respected but as long as the philosophy of this API stay the same.

## Version 1.0

### Definition
```go
// Explicit simple type for increase readability
type EventKey string
type TaskKey string
type OutputKey string
type Data [key:string]:Any

// Go-like version
type TaskHandler func(execution Execution) (outputKey OutputKey, outputData Data)

// TypeScript-like version
type Outputs [key:OutputKey]:func(Data)
type TaskHandler func(inputs Data, outputs Outputs, execution Execution)

// Task Execution's data
type Execution {
  task        TaskKey // Task's key to execute
  inputs      Data    // Inputs data to use for the execution 
  executionID string  // Execution ID
}

interface Service {
  // Constructor function of Service
  // This function returns an initialized Service
  constructor()

  // Register a task with a key and a handler function
  // TaskKey have to be defined in the service's file as well as the task's inputs and outputs
  task(task TaskKey, handler TaskHandler)

  // Start to listen for Task Execution
  listen()

  // Second version of listen function that directly accept a list of Task.
  // Only for language than are flexible enough to accept default parameter's value.
  // Users can use both the task and this function. If a Task has already been registered, it should be replaced.
  listen([key:TaskKey]:TaskHandler)

  // Immediately emit the event to Core
  emit(event EventKey, data Data)

  // Close all connection to Core
  close()
}

```

### Example of implementation

#### TypeScript

```typescript
import { Service, Data, Outputs, Execution } from "mesg-service"

function main() {
  // Init the service
  const service = new Service()

  // Register task
  service.task('__TASK_KEY_1__', function (inputs: Data, outputs: Outputs, execution: Execution) {
    outputs.__OUTPUT_KEY__(__OUTPUT_DATA__)
  })
  service.task('__TASK_KEY_2__', ({ bar }, { success }) => success({'foo': bar + 'foo'}))

  // Start to listen task's executions
  service.listen()

  // Listen also accept an Object of tasks
  service.listen({
    '__TASK_KEY_1__': function (inputs: Data, outputs: Outputs, execution: Execution) {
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
  err = service.Task("__TASK_KEY__", func(execution *mesg.Execution) (outputKey mesg.OutputKey, outputData mesg.OutputData) {
    var inputData InputData
    execution.Data(&inputData)
    return "__OUTPUT_KEY__", &OutputData{
      Foo: inputData.Bar + "foo",
    }
  })

  // Start to listen task's executions
  err = service.Listen()

  // Emit an event
  err = service.Emit("__EVENT_KEY__", &eventData{ Foo: "Bar" })

// Close all connection to Core
  err = service.Close()
}
```
