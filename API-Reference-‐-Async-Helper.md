The `AsyncHelper` class in the Matrix package provides a JavaScript-like asynchronous task handling interface, allowing developers to define and manage asynchronous tasks using the familiar `then()` and `catch()` methods. This class simplifies the execution of asynchronous operations in PHP and offers full control over task lifecycle events such as pausing, resuming, canceling, and retrying. Below is the API reference for the `AsyncHelper` class, which implements the `AsyncHelperInterface`.

---

### **Properties**

- **`$promise`**  
  *Type*: `callable`  
  *Description*: The promise or task to be executed asynchronously. This is the core function that defines the task logic.

- **`$onSuccess`**  
  *Type*: `callable|null`  
  *Description*: A callback to be invoked when the task completes successfully.

- **`$onError`**  
  *Type*: `callable|null`  
  *Description*: A callback to be invoked when an error occurs during task execution.

- **`$error`**  
  *Type*: `Throwable|null`  
  *Description*: Holds any error that occurred during the task execution.

- **`$result`**  
  *Type*: `mixed|null`  
  *Description*: The result of the task once it has completed.

- **`$errorHandler`**  
  *Type*: `ErrorHandler`  
  *Description*: An instance of the error handler to manage task errors. If no error handler is provided, a default `Handler` is used.

- **`$task`**  
  *Type*: `Task`  
  *Description*: The task object that executes the asynchronous operation.

- **`$taskStarted`**  
  *Type*: `bool`  
  *Description*: A flag to indicate whether the task has started or not.

---

### **Constructor**

#### `__construct(callable $promise, ?ErrorHandler $errorHandler = null)`

- *Description*: Initializes the `AsyncHelper` with the provided task (promise) and an optional error handler. If no error handler is provided, the default `Handler` is used.
- *Parameters*:
  - `$promise` (`callable`): The asynchronous task to be executed.
  - `$errorHandler` (`ErrorHandler|null`): Optional error handler for managing errors.

---

### **Methods**

#### `then(callable $callback): self`

- *Description*: Sets the success callback to be executed when the task completes. Automatically starts the task.
- *Parameters*:
  - `$callback` (`callable`): The callback to be invoked upon successful task completion.
- *Returns*: `self` - Allows for method chaining.

---

#### `catch(callable $callback): self`

- *Description*: Sets the error callback to be executed when an error occurs during task execution. Automatically starts the task.
- *Parameters*:
  - `$callback` (`callable`): The callback to be invoked when an error occurs.
- *Returns*: `self` - Allows for method chaining.

---

#### `start(): void`

- *Description*: Starts the asynchronous task if it has not already started. If an error has occurred or is triggered during execution, the error handler will manage it.
- *Throws*: `Throwable` if an error occurs during task execution and no error handler is set.

---

#### `pause(): void`

- *Description*: Pauses the task if it is currently running. This allows the task to be resumed later.
- *Returns*: `void`

---

#### `resume(): void`

- *Description*: Resumes a paused task and continues its execution from where it was suspended.
- *Returns*: `void`

---

#### `cancel(): void`

- *Description*: Cancels the task if it is running or paused. A canceled task cannot be resumed.
- *Returns*: `void`

---

#### `retry(): void`

- *Description*: Retries the task by resetting its state and restarting it. The task can only be retried if it has failed or completed.
- *Returns*: `void`

---

#### `getStatus(): TaskStatus`

- *Description*: Returns the current status of the task (e.g., `PENDING`, `RUNNING`, `COMPLETED`, `FAILED`, `PAUSED`, `CANCELED`).
- *Returns*: `TaskStatus` - The current task status.

---

#### `getResult()`

- *Description*: Retrieves the result of the task once it has completed.
- *Returns*: `mixed` - The result of the task.
- *Throws*: `Throwable` if the task has not completed successfully.

---

#### `getTask(): Task`

- *Description*: Returns the underlying `Task` object associated with this `AsyncHelper`.
- *Returns*: `Task` - The task object.

---

#### `isCompleted(): bool`

- *Description*: Checks if the task has completed.
- *Returns*: `bool` - `true` if the task is completed, `false` otherwise.

---

### **Example Usage**

```php
use Matrix\AsyncHelper;
use Matrix\Task;

// Define an asynchronous task
$asyncTask = new AsyncHelper(function () {
    // Simulate a task
    return "Task completed successfully!";
});

// Define success and error handlers
$asyncTask
    ->then(function ($result) {
        echo $result; // Output: Task completed successfully!
    })
    ->catch(function ($error) {
        echo "Error: " . $error->getMessage();
    });

// Pause, resume, and cancel the task
$asyncTask->pause();
$asyncTask->resume();
$asyncTask->cancel();
```