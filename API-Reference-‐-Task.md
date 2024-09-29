The `Task` class in the Matrix package is designed to manage asynchronous tasks in PHP using Fibers. It allows developers to define, start, pause, resume, cancel, retry, and handle errors in tasks with a streamlined and JavaScript-like API. Below is the API reference for the `Task` class, outlining its methods, properties, and expected behavior.

---

### **Properties**

- **`$fiber`**:  
  *Type*: `Fiber`  
  *Description*: The fiber instance responsible for running the task asynchronously.

- **`$callable`**:  
  *Type*: `callable`  
  *Description*: The original function that defines the task's logic.

- **`$status`**:  
  *Type*: `TaskStatus` (Enum)  
  *Description*: The current status of the task. Possible values include `PENDING`, `RUNNING`, `COMPLETED`, `FAILED`, `PAUSED`, `CANCELED`.

- **`$errorHandler`**:  
  *Type*: `ErrorHandler|null`  
  *Description*: An optional error handler for managing task errors.

- **`$result`**:  
  *Type*: `mixed`  
  *Description*: Stores the result of the task once completed.

---

### **Constructor**

#### `__construct(callable $callable, ?HandlerInterface $errorHandler = null)`

- *Description*: Initializes a new task with the provided callable function and sets the initial task status to `PENDING`.
- *Parameters*:
  - `$callable` (callable): The function that defines the task's execution.
  - `$errorHandler` (`ErrorHandler|null`): Optional error handler for managing errors during task execution.
  
---

### **Methods**

#### `start(): void`

- *Description*: Starts the task by activating its associated fiber. Sets the task status to `RUNNING`. If the task completes, it updates the status to `COMPLETED`.
- *Throws*: 
  - `Exception` if the task has already started or fails during execution.
  
---

#### `isStarted(): bool`

- *Description*: Returns whether the task has started and is running.
- *Returns*: `bool` - `true` if the task is running, `false` otherwise.
  
---

#### `isCompleted(): bool`

- *Description*: Returns whether the task has completed.
- *Returns*: `bool` - `true` if the task is completed, `false` otherwise.
  
---

#### `getStatus(): TaskStatus`

- *Description*: Returns the current status of the task.
- *Returns*: `TaskStatus` - The current task status (e.g., `PENDING`, `RUNNING`, `COMPLETED`, `PAUSED`, `FAILED`, `CANCELED`).
  
---

#### `cancel(): void`

- *Description*: Cancels the task if it is not already canceled or completed.
- *Throws*:
  - `Exception` if the task is already canceled or completed.
  
---

#### `retry(): void`

- *Description*: Retries the task by resetting its fiber. This method can only be called if the task has either failed or completed.
- *Throws*:
  - `Exception` if the task is not in a `FAILED` or `COMPLETED` state.

---

#### `pause(): void`

- *Description*: Pauses the task if it is currently running.
- *Throws*: 
  - `Exception` if the task is not in a running state.
  
---

#### `resume(): void`

- *Description*: Resumes a paused task. Changes the task status back to `RUNNING` once resumed.
- *Throws*:
  - `Exception` if the task is not paused.

---

#### `getResult()`

- *Description*: Retrieves the result of the task once it is completed.
- *Returns*: `mixed` - The result of the task.
- *Throws*: 
  - `Exception` if the task has not yet completed.

---

#### `setStatus(TaskStatus $status): void`

- *Description*: Updates the task's status to a given `TaskStatus` enum value.
- *Parameters*:
  - `$status` (`TaskStatus`): The new task status.
  
---

#### `handleError(Throwable $e): void`

- *Description*: Handles any errors that occur during task execution. If an error handler is provided, it uses the handler; otherwise, it rethrows the error.
- *Parameters*: 
  - `$e` (`Throwable`): The error or exception that occurred.
- *Throws*: 
  - `Throwable` if no error handler is defined.
  
---

### **Example Usage**

```php
use Matrix\Task;
use Matrix\Enum\TaskStatus;
use Matrix\Exceptions\Handler;

// Creating a task
$task = new Task(function () {
    return "Task completed!";
});

// Starting the task
$task->start();

// Getting the result
if ($task->isCompleted()) {
    echo $task->getResult(); // Output: Task completed!
}

// Handling errors with a custom error handler
$taskWithError = new Task(function () {
    throw new \RuntimeException('Something went wrong');
}, new Handler());

try {
    $taskWithError->start();
} catch (\Throwable $e) {
    echo $e->getMessage(); // Output: Something went wrong
}
```

---

### **Task Status**

The `TaskStatus` enum defines the possible states a task can be in:

- `PENDING`: The task is initialized but not yet started.
- `RUNNING`: The task is currently in progress.
- `COMPLETED`: The task has successfully completed.
- `FAILED`: The task has failed due to an error.
- `PAUSED`: The task is paused.
- `CANCELED`: The task has been canceled.