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
  const service = new Service()

  service.emit(__EVENT_KEY__, __EVENT_DATA__)

  const taskB = new Task('__TASK_KEY__', function (execution: Execution): Output {
    return new Output(__OUTPUT_KEY__, __OUTPUT_DATA__)
  })

  service.listen(
    taskB,
    new TaskA()
  )
  //OR
  service.listen('__TASK_KEY__', function (execution: Execution): Output {
    return new Output(__OUTPUT_KEY__, __OUTPUT_DATA__)
  })
  service.listen(taskB)
  service.listen(new TaskA())

  // Later
  service.close()
}

class TaskA implements Taskable {
  key(): TaskKey {
    return "__TASK_KEY__"
  }
  execute(execution: Execution): Output {
    return new Output("__OUTPUT_KEY__", {
      bar: execution.data.foo + "bar",
    })
  }
}
```

#### JavaScript

```js
const mesg = require('mesg-service')
const service = new mesg.Service()

service.emit(__EVENT_KEY__, __EVENT_DATA__)

service.listen({
  // v1
  __TASK_1_KEY__: function (inputs, outputs) {
    return outputs.__OUTPUT_KEY__(__OUTPUT_DATA__)
  },
  // v2
  __TASK_2_KEY__: function (inputs) {
    return {
      key: __OUTPUT_KEY__
      data: __OUTPUT_DATA__
    }
  },
  // v3
  __TASK_2_KEY__: function (inputs) {
    return new mesg.Output(__OUTPUT_KEY__, __OUTPUT_DATA__)
  }
})

  // v4
service.listen(
  new mesg.Task(__TASK_2_KEY__, function (inputs) {
    return new mesg.Output(__OUTPUT_KEY__, __OUTPUT_DATA__)
  })
)

// v5
service.listen(__TASK_2_KEY__, function (inputs) {
  return new mesg.Output(__OUTPUT_KEY__, __OUTPUT_DATA__)
})

// Later
service.close()
```

#### Go

```go
import (
	mesg "mesg-foundation/go-service"
)

func main() {
  service, err := mesg.New()
  defer service.Close()

  err := service.Emit("__EVENT_KEY__", &eventData{ Foo: "Bar" })

  taskB := mesg.NewTask("__TASK_KEY_1__", func(execution *mesg.Execution) (outputKey mesg.OutputKey, outputData mesg.OutputData) {
    var inputData InputData
    execution.Data(&inputData)
    return "__OUTPUT_KEY__", &OutputData{
      Foo: inputData.Bar + "foo",
    }
  })

  err := service.Listen(
    taskB
    new(TaskA), //TaskA struct implements the Taskable interface. See below.
  )
}

type TaskA struct {}

func (t *TaskA) Key() mesg.TaskKey {
  return "__TASK_KEY__"
}

func (t *TaskA) Execute(execution *mesg.Execution) (outputKey mesg.OutputKey, outputData mesg.OutputData) {
  var inputData InputData
  execution.Data(&inputData)
  return "__OUTPUT_KEY__", &OutputData{
    Bar: execution.Foo + "bar",
  }
}
```
