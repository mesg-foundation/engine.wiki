The following code is a language agnostic API that MESG Application Libraries should respect as much as possible.

Language specific habits **should** be respected but as long as the philosophy of this API stay the same.

## Version 1.0

### Definition
```go
// Option for the constructor of the Application
type Option {
  endpoint string // Endpoint of MESG Core
}

// Event's conditions to use with the WhenEvent function
type EventCondition {
  key string  // Event's key to listen from
  data JSON   // Data that should match the event's data
}

// Represents an Event with its Key and Data
type Event {
  key string  // Event's key
  data JSON   // Event's data
}

// Result's conditions to use with the WhenResult function
type ResultCondition {
  task string   // Key of a task to listen from
  output string // Key of the output of a task to listen from
  data JSON     // Data that should match the output's data
}

type Result {
  task string   // Task's key of the result
  output string // Output's key of the result
  data JSON     // Result's data
}

// Contains the common functions to interact with MESG Core
interface Application {
  // Constructor function of Application
  // This function accepts options to configure the application as parameters
  // and return the initialized Application
  constructor(options Option) Application

  // Create a Event's Emitter based on a mandatory Service ID and optional
  // Event's Conditions to configure the Emitter
  whenEvent(service string, conditions EventCondition) Emitter<Event>

  // Create a Result's Emitter based on a mandatory Service ID and optional
  // Result's Conditions to configure the Emitter
  whenResult(service string, conditions ResultCondition) Emitter<Result>

  // Close all created Emitters and any connection to MESG Core
  close()
}

// Returns by whenXXXX functions, Emitter allows custom filtering
// and data manipulation. It also allows to specify the task to execute
// thanks to the Executor's implementation
interface Emitter<T> implements Executor {
  // Filter out the event/result if the callback function returns false
  // Filter can be chain with other Filter functions but only one map function
  filter(callback func(T) bool) Emitter<T>

  // Map's callback transforms Event/Result into any JSON data
  // Can be use only once
  map(callback func(T) JSON) Executor
}

// Returns by whenXXXX, filter and map functions.
interface Executor {
  // Specify the task to execute by passing as parameters the service's ID
  // and the task's key
  execute(service string, task string) Listener
}

// Returns by execute function
interface Listener {
  // Close the associated Emitter and thus stop future task's execution
  close()
}
```

### Example of implementation

#### JS
```js
const app = require('mesg-application')({
  endpoint: 'localhost:50052'
})
const eventListener = app
  .whenEvent('SERVICE_ID_1', {
    key: 'EVENT_KEY_1'
  })
  .filter(event => event.data.foo === 'bar')
  // Filter functions can be chained indefinitely
  .filter(event => event.data.bar === 'foo')
  // Maximum only one map function can be use
  .map(event => ({
    foo: event.foo + 'bar',
    bar: 42
  }))
  .execute('SERVICE_ID_2', 'TASK_KEY_1')

// Later
eventListener.close()
app.close()

// Smallest use:
app.whenEvent('SERVICE_ID_1').execute('SERVICE_ID_2', 'TASK_KEY_1')
```

#### Go

```go
import (
	mesg "mesg-foundation/go-application"
)

func main() {
  app, err := mesg.New(mesg.EndpointOption("localhost:3737"))

  eventListener, err := app.WhenEvent("SERVICE_ID_1", mesg.KeyEventCondition("EVENT_KEY_1"))
    .Filter(func(event *mesg.Event) bool {
      var eventData EventData
      event.Data(&eventData)
      return eventData.Foo == "bar"
    })
    // Filter functions can be chained indefinitely
    .Filter(func(event *mesg.Event) bool {
      var eventData EventData
      event.Data(&eventData)
      return eventData.Bar == "foo"
    })
    // Maximum only one map function can be use
    .Map(func(event *mesg.Event) interface{} {
      var eventData EventData
      event.Data(&eventData)
      return &TaskData{
        Foo: eventData.Foo + "bar",
        Bar: 42
      }
    })
    .Execute("SERVICE_ID_2", "TASK_KEY_1")
  defer eventListener.Close()
  defer app.Close()

  // Smallest use
  app.WhenEvent("SERVICE_ID_1").Execute("SERVICE_ID_2", "TASK_KEY_1")
}
```
