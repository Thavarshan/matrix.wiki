The `AsyncPromise` class provides a JavaScript-like promise interface to ReactPHP promises, allowing you to handle asynchronous operations using familiar `then()` and `catch()` methods. By wrapping a ReactPHP `PromiseInterface`, `AsyncPromise` offers a convenient and fluent API for handling results and errors without needing to interact with the underlying promise directly.

---

### **Properties**

- **`$promise`**  
  *Type*: `React\Promise\PromiseInterface`  
  *Description*: The underlying ReactPHP promise representing the asynchronous operation.

---

### **Constructor**

#### `__construct(PromiseInterface $promise)`

- *Description*: Creates a new `AsyncPromise` instance from the given ReactPHP promise.
- *Parameters*:
  - `$promise` (`PromiseInterface`): The promise to wrap.

---

### **Methods**

#### `then(callable $onFulfilled): self`

- *Description*: Registers a callback to be invoked when the promise is fulfilled. The callback receives the fulfilled value. If the promise is already fulfilled, the callback is executed immediately.
- *Parameters*:
  - `$onFulfilled` (`callable`): A callback that takes one parameter—the resolved value of the promise.
- *Returns*: `self` (allows chaining)

**Usage Example:**

```php
use React\Promise\Deferred;
use Matrix\AsyncPromise;

$deferred = new Deferred();
$asyncPromise = new AsyncPromise($deferred->promise());

$asyncPromise
    ->then(function ($value) {
        echo "Value received: " . $value . "\n";
    });

// Resolve the underlying promise
$deferred->resolve("Hello, AsyncPromise!");

// Output: "Value received: Hello, AsyncPromise!"
```

---

#### `catch(callable $onRejected): self`

- *Description*: Registers a callback to be invoked if the promise is rejected. The callback receives the exception that caused the rejection. If the promise is already rejected, the callback executes immediately.
- *Parameters*:
  - `$onRejected` (`callable`): A callback that takes one parameter—an exception representing the error.
- *Returns*: `self` (allows chaining)

**Usage Example:**

```php
use React\Promise\Deferred;
use Matrix\AsyncPromise;

$deferred = new Deferred();
$asyncPromise = new AsyncPromise($deferred->promise());

$asyncPromise
    ->catch(function ($error) {
        echo "Caught error: " . $error->getMessage() . "\n";
    });

// Reject the underlying promise
$deferred->reject(new \RuntimeException("Something went wrong!"));

// Output: "Caught error: Something went wrong!"
```

---

### **Chaining Examples**

You can chain multiple `then()` calls to process the resolved value step-by-step:

```php
use React\Promise\Deferred;
use Matrix\AsyncPromise;

$deferred = new Deferred();
$asyncPromise = new AsyncPromise($deferred->promise());

$asyncPromise
    ->then(function ($value) {
        // First handler transforms the value
        return strtoupper($value);
    })
    ->then(function ($value) {
        // Second handler receives the transformed value
        echo "Transformed value: " . $value . "\n";
    });

$deferred->resolve("hello");

// Output: "Transformed value: HELLO"
```

You can also chain `then()` and `catch()` together for more complex scenarios:

```php
use React\Promise\Deferred;
use Matrix\AsyncPromise;

$deferred = new Deferred();
$asyncPromise = new AsyncPromise($deferred->promise());

$asyncPromise
    ->then(function ($value) {
        if ($value < 10) {
            throw new \Exception("Value is too small!");
        }
        return $value * 2;
    })
    ->then(function ($value) {
        echo "Doubled value: " . $value . "\n";
    })
    ->catch(function ($error) {
        echo "Error: " . $error->getMessage() . "\n";
    });

$deferred->resolve(5);

// Output: "Error: Value is too small!"
```

---

### **Key Points**

- The `AsyncPromise` class depends on a ReactPHP `PromiseInterface`. You typically get this from another part of your code that returns React promises.
- `then()` callbacks handle successful results, `catch()` callbacks handle errors.
- Both `then()` and `catch()` return `$this`, enabling a fluent API for chaining multiple handlers.
- Handlers are called in the order they are registered, and `then()` handlers can transform the value passed to subsequent handlers.

By using `AsyncPromise`, you can write asynchronous code in PHP that feels more intuitive and similar to JavaScript’s promise handling, making complex asynchronous flows easier to manage and understand.