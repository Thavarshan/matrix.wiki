## Purpose

The `async()` function allows you to easily run a given callable in a child process and handle its result or error using a promise-like interface. By leveraging `AsyncProcessManager` under the hood, `async()` removes the need for direct process management, and by returning an `AsyncPromise`, it provides a familiar `.then()` and `.catch()` pattern for asynchronous code.

---

## Function Definition

#### `async(callable $callable): AsyncPromise`

- **Description**: Runs the provided `$callable` in a separate process via `AsyncProcessManager` and returns an `AsyncPromise` representing the eventual outcome of that callable. When the callable finishes, you can handle its result with `then()` or handle errors with `catch()`.
- **Parameters**:
  - `$callable` (`callable`): The function or closure to execute in the child process. It should return a value or throw an exception.
- **Returns**: `AsyncPromise` - A promise-like object that can be chained with `then()` and `catch()`.

**Key Notes**:
- The `$callable` is run in a child process using `pcntl_fork()`, allowing true parallelism and non-blocking behavior.
- Any exceptions thrown in the child process are caught, serialized, and re-thrown in the parent, allowing straightforward error handling via `catch()`.
- The returned `AsyncPromise` uses ReactPHP’s promise under the hood, but you interact with it using a more JavaScript-like API.

---

## Usage Examples

**Basic Success Scenario:**

```php
async(fn() => "Hello, world!")
    ->then(function ($result) {
        echo $result; // Outputs: Hello, world!
    })
    ->catch(function ($error) {
        echo "Error: " . $error->getMessage();
    });
```

In this example, the callable returns "Hello, world!". The promise resolves to that string, which is then printed by the `then()` callback.

**Handling Errors:**

```php
async(fn() => throw new RuntimeException("Something went wrong"))
    ->then(fn($result) => print("This won't be called"))
    ->catch(fn($error) => print("Caught error: " . $error->getMessage()));
// Outputs: Caught error: Something went wrong
```

If the callable throws an exception, the returned promise rejects. The `catch()` callback receives the exception, allowing you to handle it gracefully.

**Chaining Transformations:**

```php
async(fn() => 10)
    ->then(fn($value) => $value * 2) // transforms 10 -> 20
    ->then(fn($value) => "The doubled value is $value") // transforms 20 -> "The doubled value is 20"
    ->then(fn($message) => print($message . "\n")) // Outputs: The doubled value is 20
    ->catch(fn($e) => print("Error: " . $e->getMessage()));
```

You can attach multiple `then()` calls to process and transform the result step by step. If an error occurred at any point, `catch()` would handle it.

---

## Key Points

- **No Direct Process Management**: `async()` abstracts away the complexity of forking and managing child processes, focusing on an easy-to-use API.
- **Non-Blocking**: Execution runs asynchronously. Your main script continues without waiting, and the callback runs when the child’s result arrives.
- **Familiar Promise API**: By returning an `AsyncPromise`, the `async()` function makes asynchronous operations feel similar to JavaScript promises, lowering the learning curve.
- **Error Transparency**: Exceptions thrown in the child process seamlessly appear in the parent context, making debugging and error handling straightforward.

---

Using the `async()` helper, you can write more concurrent and efficient PHP applications with minimal boilerplate code. It’s an ideal starting point for those who want to leverage asynchronous tasks without delving into low-level process handling or complex promise logic.