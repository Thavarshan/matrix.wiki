The `Handler` class in the Matrix package provides a customizable error-handling mechanism for managing task failures. It supports retrying failed tasks based on a list of recoverable exceptions and allows logging errors through a custom logger. Below is the API reference for the `Handler` class, which implements the `ErrorHandler` interface.

---

### **Properties**

- **`$recoverableExceptions`**  
  *Type*: `array<string>`  
  *Description*: A list of exception class names that are considered recoverable and can trigger a task retry. This is a static property shared across instances.

- **`$retryCount`**  
  *Type*: `array<string, int>`  
  *Description*: An associative array where keys represent unique context identifiers (e.g., task IDs), and values represent the number of retry attempts made.

- **`$maxRetries`**  
  *Type*: `int`  
  *Description*: The maximum number of retry attempts allowed for a given context (e.g., task).

- **`$logger`**  
  *Type*: `callable|null`  
  *Description*: An optional custom logger or callback for logging errors. If no logger is provided, `error_log()` will be used as the default.

---

### **Constructor**

#### `__construct(int $maxRetries = 3, array $recoverableExceptions = [], ?callable $logger = null)`

- *Description*: Initializes the error handler with a specified number of maximum retries, a list of recoverable exceptions, and an optional logger for error logging.
- *Parameters*:
  - `$maxRetries` (`int`): Maximum number of retry attempts allowed for a context (default is 3).
  - `$recoverableExceptions` (`array`): List of exception class names that can trigger a retry.
  - `$logger` (`callable|null`): An optional custom logger or callback for logging errors.

---

### **Methods**

#### `handle(string $contextId, $context, Throwable $e): void`

- *Description*: Handles errors in any context, such as a task, request, or response. For tasks, it will attempt to retry the task if the error is recoverable.
- *Parameters*:
  - `$contextId` (`string`): Unique identifier for the context (e.g., task ID).
  - `$context` (`mixed`): The context in which the error occurred (usually a `Task` object).
  - `$e` (`Throwable`): The exception or error that occurred.

---

#### `handleTaskError(string $contextId, Task $task, Throwable $e): void`

- *Description*: Handles errors specific to `Task` objects. Logs the error, sets the task status to `FAILED`, and retries the task if the error is recoverable.
- *Parameters*:
  - `$contextId` (`string`): The unique task identifier.
  - `$task` (`Task`): The task that encountered the error.
  - `$e` (`Throwable`): The exception that caused the task to fail.

---

#### `logTaskError(string $taskId, Task $task, Throwable $e): void`

- *Description*: Logs the error for a task, providing context and details about the failure.
- *Parameters*:
  - `$taskId` (`string`): Unique task identifier.
  - `$task` (`Task`): The task object that encountered the error.
  - `$e` (`Throwable`): The exception that caused the task to fail.

---

#### `logGenericError(string $contextId, $context, Throwable $e): void`

- *Description*: Logs an error for non-task contexts, providing context and details about the failure.
- *Parameters*:
  - `$contextId` (`string`): Unique identifier for the context.
  - `$context` (`mixed`): The context in which the error occurred (e.g., a request or response object).
  - `$e` (`Throwable`): The exception that caused the error.

---

#### `shouldRetry(string $taskId, Task $task, Throwable $e): bool`

- *Description*: Determines if a task should be retried based on the type of exception and the current retry count.
- *Parameters*:
  - `$taskId` (`string`): Unique task identifier.
  - `$task` (`Task`): The task object that encountered the error.
  - `$e` (`Throwable`): The exception that occurred.
- *Returns*: `bool` - `true` if the task should be retried, `false` otherwise.

---

#### `retryTask(string $taskId, Task $task): void`

- *Description*: Retries a task if it has encountered a recoverable error and the retry count is below the maximum allowed.
- *Parameters*:
  - `$taskId` (`string`): Unique task identifier.
  - `$task` (`Task`): The task object to retry.

---

#### `handleFinalFailure(string $taskId, Task $task, Throwable $e): void`

- *Description*: Handles the final failure of a task after all retry attempts have been exhausted. Logs the final failure for debugging or monitoring purposes.
- *Parameters*:
  - `$taskId` (`string`): Unique task identifier.
  - `$task` (`Task`): The task object that failed.
  - `$e` (`Throwable`): The exception that caused the final failure.

---

#### `setRecoverableExceptions(array $recoverableExceptions): void`

- *Description*: Sets the list of recoverable exceptions that can trigger a task retry.
- *Parameters*:
  - `$recoverableExceptions` (`array<string>`): Array of exception class names considered recoverable.

---

### **Example Usage**

```php
use Matrix\Task;
use Matrix\Exceptions\Handler;
use Throwable;

// Define an error handler with custom recoverable exceptions and a logger
$errorHandler = new Handler(
    5, // Max retries
    [\RuntimeException::class], // Recoverable exceptions
    function ($message) {
        echo $message; // Custom logger
    }
);

// Define a task that might throw an exception
$task = new Task(function () {
    throw new \RuntimeException('Task failed.');
}, $errorHandler);

try {
    $task->start();
} catch (Throwable $e) {
    $errorHandler->handle('task_1', $task, $e);
}

// Check if the task is retried or failed
if ($task->getStatus() === TaskStatus::FAILED) {
    echo 'Task permanently failed.';
}
```