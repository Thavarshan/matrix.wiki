The `AsyncProcessManager` class orchestrates the asynchronous execution of tasks by forking child processes, running user-defined callables in those children, and then communicating results or errors back to the parent process. By integrating with ReactPHP’s event loop and using stream sockets for IPC, `AsyncProcessManager` enables truly parallel, non-blocking asynchronous execution in PHP.

---

### **Purpose and Behavior**

`AsyncProcessManager` is responsible for:

- **Forking Child Processes**: Uses `pcntl_fork()` to create separate processes that run the provided callable.
- **IPC for Results & Errors**: Sets up a stream socket pair for inter-process communication. The child sends serialized data (results or errors) back to the parent.
- **Non-Blocking Reads**: Registers a read stream on the ReactPHP event loop so the parent process never blocks waiting for the child's output.
- **Automatic Serialization**: Serializes results and exceptions. The parent unserializes them, raising exceptions in the parent context if the child failed.

---

### **Methods**

#### `fork(callable $callable): PromiseInterface`

- **Description**: Forks a new child process to run the provided callable asynchronously.  
  In the child:  
  - Executes `$callable`.  
  - Serializes its result or thrown exception and writes it to the socket.  
  In the parent:  
  - Returns a React promise that resolves with the child's result or rejects with an exception once the child's data is received and processed.
- **Parameters**:
  - `$callable` (`callable`): The function to run in the child process.
- **Returns**: `PromiseInterface<mixed, \Throwable>`  
  The promise resolves with the child's return value or rejects with an exception if the child failed.
- **Throws**:
  - `\RuntimeException` if `pcntl_fork()` or IPC setup fails.

**Usage Example**:
```php
use Matrix\AsyncProcessManager;

$manager = new AsyncProcessManager();

$promise = $manager->fork(function () {
    // Simulate work in the child process
    usleep(500000); // 0.5s delay
    return "Child completed successfully";
});

$promise->then(function ($result) {
    echo $result . "\n"; // "Child completed successfully"
})->otherwise(function ($error) {
    echo "Error: " . $error->getMessage() . "\n";
});
```

---

### **Protected Methods**

#### `createSocketPair(): array{0: resource, 1: resource}`

- **Description**: Creates a pair of connected stream sockets for communication between the parent and child.  
- **Returns**: An array containing two stream resources: `[parentSocket, childSocket]`.
- **Throws**:
  - `\RuntimeException` if the socket pair cannot be created.

Although `createSocketPair()` is protected (not called directly by user code), it’s essential for setting up IPC. If you extend this class, you may leverage or override it.

---

#### `runChildCallable(callable $callable, $childSocket): void`

- **Description**: Runs the given `$callable` in the child process context and writes the serialized result (or error) to `$childSocket`.
- **Parameters**:
  - `$callable` (`callable`): The function to execute in the child process.
  - `$childSocket` (resource): The writable socket resource for sending data back to the parent.

This method is called internally after forking. It’s not intended for direct use, but can be overridden if you subclass `AsyncProcessManager` to customize serialization behavior.

---

#### `createDeferredPromise($parentSocket, int $pid): PromiseInterface`

- **Description**: Creates a ReactPHP `Deferred` and returns its `PromiseInterface`.  
  Registers a read stream with the event loop that, when triggered, reads the child's output, cleans up resources, and resolves or rejects the deferred promise based on the child's returned data.
- **Parameters**:
  - `$parentSocket` (resource): The parent’s end of the socket pair for reading the child’s data.
  - `$pid` (int): The process ID of the child process.
- **Returns**: `PromiseInterface<mixed, \Throwable>`  
  A promise resolved or rejected when the child's data is read and processed.

This method is not typically called directly; it forms part of the internal process of bridging the child's output to a promise in the parent.

---

#### `handleChildData($data, Deferred $deferred): void`

- **Description**: Processes the raw data from the child process.  
  - If `$data` is invalid or empty, rejects the `Deferred` with an appropriate exception.  
  - If the data unserializes successfully and contains an `error` key, constructs and throws an exception in the parent.  
  - If the data contains a `result`, resolves the `Deferred` with that result.
- **Parameters**:
  - `$data` (`string|false`): The raw serialized data from the child or `false` if reading failed.
  - `$deferred` (`Deferred`): The deferred object to resolve or reject.

This method ensures proper error handling and result extraction.

---

#### `createErrorException(array $errorDetails): \Throwable`

- **Description**: Builds a `\Throwable` object from the child’s serialized error details, preserving message, file, line, and trace information.
- **Parameters**:
  - `$errorDetails` (array): Contains `type`, `message`, `file`, `line`, `trace`.
- **Returns**: A constructed `\Throwable` object (defaulting to `\RuntimeException` if the `type` is not a subclass of `\Throwable`).

This method allows the parent to re-throw child exceptions as if they occurred locally, simplifying debugging and error handling.

---

### **Behavior Notes**

- Tasks run in **parallel** child processes, enabling true concurrency.
- The parent never blocks on reading results; it relies on ReactPHP’s event loop to handle data arrival asynchronously.
- All interaction with this class is typically done through the `fork()` method. The other methods handle the internal mechanics of process creation, IPC, and promise resolution.

---

### **Example Usage**

**Running a Synchronous Task in a Child:**
```php
use Matrix\AsyncProcessManager;
use React\Promise\PromiseInterface;

$manager = new AsyncProcessManager();

$promise = $manager->fork(function () {
    // Heavy computation or blocking I/O here
    for ($i = 0; $i < 3; $i++) {
        usleep(200000); // Simulate work
    }
    return "Computation done!";
});

/** @var PromiseInterface $promise */
$promise->then(function ($result) {
    echo $result . "\n"; // "Computation done!"
})->otherwise(function ($error) {
    echo "Error: " . $error->getMessage() . "\n";
});
```

**Handling Errors:**
```php
$promise = $manager->fork(function () {
    throw new \Exception("Child process error");
});

$promise->then(function ($result) {
    echo "Unexpected success: $result\n";
})->otherwise(function ($error) {
    echo "Caught error: " . $error->getMessage() . "\n";
    // "Caught error: Child process error"
});
```

---

### **Key Points**

- `AsyncProcessManager` abstracts away the complexity of using `pcntl_fork()` directly.
- The returned promise integrates seamlessly with ReactPHP’s event loop and promise ecosystem.
- Errors in the child process are re-thrown in the parent, simplifying asynchronous error handling.

By using `AsyncProcessManager`, you can run arbitrary PHP code in parallel child processes without blocking your main script, letting you build more responsive and efficient PHP applications.