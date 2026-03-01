# 🐘 OOP PHP Challenges

A progressive set of Object-Oriented PHP challenges to sharpen your skills — from fundamentals to advanced patterns.

---

## 📋 Table of Contents

- [Level 1 — Fundamentals](#level-1--fundamentals)
- [Level 2 — Intermediate](#level-2--intermediate)
- [Level 3 — Advanced](#level-3--advanced)
- [Level 4 — Design Patterns](#level-4--design-patterns)
- [Level 5 — Dependency Injection](#level-5--dependency-injection)
- [How to Submit / Test](#how-to-submit--test)

---

## Level 1 — Fundamentals

### 🟢 Challenge 1: Bank Account

**Goal:** Practice classes, properties, and methods.

**Instructions:**
- Create a `BankAccount` class with:
  - Properties: `owner` (string), `balance` (float)
  - Constructor that initializes both properties
  - Method `deposit(float $amount): void`
  - Method `withdraw(float $amount): bool` — returns `false` if insufficient funds
  - Method `getBalance(): float`

**Example Usage:**
```php
$account = new BankAccount("Alice", 500.00);
$account->deposit(200.00);
$account->withdraw(100.00);
echo $account->getBalance(); // 600.00
```

---

### 🟢 Challenge 2: Rectangle & Circle

**Goal:** Practice encapsulation and computed properties.

**Instructions:**
- Create a `Rectangle` class with `width` and `height`
- Create a `Circle` class with `radius`
- Both must have:
  - `area(): float`
  - `perimeter(): float`
- All properties must be **private** with getters/setters
- Setters must throw `InvalidArgumentException` for negative values

---

### 🟢 Challenge 3: Student Grade Book

**Goal:** Work with arrays inside objects.

**Instructions:**
- Create a `Student` class with:
  - `name`, `grades` (array of floats)
  - `addGrade(float $grade): void`
  - `getAverage(): float`
  - `getHighest(): float`
  - `getLowest(): float`
  - `isPassing(float $passMark = 50.0): bool`

---

## Level 2 — Intermediate

### 🟡 Challenge 4: Shape Hierarchy

**Goal:** Practice inheritance and abstract classes.

**Instructions:**
- Create an `abstract class Shape` with:
  - `abstract public function area(): float`
  - `abstract public function perimeter(): float`
  - Concrete method `describe(): string` → returns `"I am a [ClassName] with area [X]"`
- Extend it with: `Triangle`, `Rectangle`, `Circle`
- Create a function `totalArea(array $shapes): float` that accepts `Shape[]`

---

### 🟡 Challenge 5: Logger Interface

**Goal:** Practice interfaces and polymorphism.

**Instructions:**
- Define interface `LoggerInterface`:
  - `log(string $level, string $message): void`
  - `getLogs(): array`
- Implement:
  - `FileLogger` — stores logs as `"[$level] $message"` in an array (simulate file)
  - `DatabaseLogger` — stores logs as associative arrays `['level' => ..., 'message' => ..., 'time' => ...]`
- Write a `App` class that accepts any `LoggerInterface` in its constructor and uses it

---

### 🟡 Challenge 6: E-Commerce Cart

**Goal:** Combine multiple classes into a mini-system.

**Instructions:**
- `Product` class: `name`, `price`, `stock`
- `CartItem` class: holds a `Product` + `quantity`
- `Cart` class:
  - `addItem(Product $product, int $qty): void`
  - `removeItem(string $productName): void`
  - `getTotal(): float`
  - `getItemCount(): int`
  - `applyDiscount(float $percent): void` — reduces total price
- Throw exceptions for: adding out-of-stock items, negative quantities

---

## Level 3 — Advanced

### 🔴 Challenge 7: Magic Methods

**Goal:** Master PHP magic methods.

**Instructions:**
- Create a `MagicBox` class that:
  - Stores arbitrary key-value pairs internally (using `__set` / `__get`)
  - Returns `"undefined"` for missing keys via `__get`
  - Supports `isset()` and `unset()` via `__isset` / `__unset`
  - Can be cast to string via `__toString` (outputs JSON of all stored values)
  - Can be called as a function via `__invoke(string $key)` to get a value

---

### 🔴 Challenge 8: Generic Collection

**Goal:** Practice type enforcement and iterability.

**Instructions:**
- Create a `TypedCollection` class that:
  - Accepts a class name in constructor: `new TypedCollection(User::class)`
  - Method `add(object $item): void` — throws if wrong type
  - Implements `Countable` → `count()`
  - Implements `Iterator` → usable in `foreach`
  - Method `filter(callable $fn): static`
  - Method `map(callable $fn): array`

---

### 🔴 Challenge 9: Event System

**Goal:** Build a simple event dispatcher.

**Instructions:**
- `EventDispatcher` class:
  - `on(string $event, callable $listener): void`
  - `emit(string $event, array $data = []): void` — calls all listeners
  - `off(string $event, callable $listener): void`
- Create at least **2 events** and **3 listeners** to demo the system
- Listeners should receive the `$data` array as argument

---

## Level 4 — Design Patterns

### 🟣 Challenge 10: Singleton — Config Manager

**Goal:** Implement the Singleton pattern.

**Instructions:**
- Create a `Config` class:
  - Private constructor
  - Static method `getInstance(): static`
  - `set(string $key, mixed $value): void`
  - `get(string $key, mixed $default = null): mixed`
  - `all(): array`
- Ensure only **one instance** exists throughout the app lifecycle

---

### 🟣 Challenge 11: Factory Pattern — Notification System

**Goal:** Use Factory to create objects.

**Instructions:**
- Notifications: `EmailNotification`, `SMSNotification`, `PushNotification`
- All implement `NotificationInterface` with `send(string $to, string $message): void`
- `NotificationFactory::create(string $type): NotificationInterface`
  - Throws `InvalidArgumentException` for unknown types
- Bonus: use `match()` expression inside the factory

---

### 🟣 Challenge 12: Observer Pattern — Stock Watcher

**Goal:** Implement Observer / Pub-Sub.

**Instructions:**
- `StockMarket` (Subject):
  - `attach(Observer $o): void`
  - `detach(Observer $o): void`
  - `setPrice(string $symbol, float $price): void` — notifies all observers
- `Observer` interface: `update(string $symbol, float $price): void`
- Implement:
  - `PriceAlertObserver` — alerts when price > threshold
  - `LoggerObserver` — logs every price change

---

## Level 5 — Dependency Injection

> **What is DI?**
> Instead of a class *creating* its own dependencies, they are *injected* from outside. This makes code loosely coupled, testable, and swappable.

---

### 🔵 Challenge 13: Constructor Injection — Mailer Service

**Goal:** Understand the most basic form of DI.

**Instructions:**
- Create a `MailerInterface` with method `send(string $to, string $subject, string $body): void`
- Implement two versions:
  - `SmtpMailer` — prints `"[SMTP] Sending to $to: $subject"`
  - `MockMailer` — stores sent emails in an array for testing; has `getSentEmails(): array`
- Create a `UserRegistrationService` that:
  - **Receives** `MailerInterface` via constructor (do NOT instantiate inside the class)
  - Method `register(string $email, string $name): void` — sends a welcome email using the injected mailer

**Example Usage:**
```php
$mailer = new SmtpMailer();
$service = new UserRegistrationService($mailer);
$service->register("alice@example.com", "Alice");

// For testing:
$mockMailer = new MockMailer();
$service = new UserRegistrationService($mockMailer);
$service->register("bob@example.com", "Bob");
var_dump($mockMailer->getSentEmails()); // inspect sent emails
```

> 🔑 **Key Concept:** The service doesn't care *which* mailer it gets — it just uses the interface.

---

### 🔵 Challenge 14: Setter & Method Injection — Report Generator

**Goal:** Practice alternative injection styles.

**Instructions:**
- Create interfaces:
  - `FormatterInterface` with `format(array $data): string`
  - `StorageInterface` with `save(string $content): bool`
- Implement:
  - `JsonFormatter` → returns JSON string
  - `CsvFormatter` → returns CSV string
  - `FileStorage` → simulates saving (returns `true`, prints path)
  - `MemoryStorage` → stores content in an array property
- Create a `ReportGenerator` class:
  - **Setter injection:** `setFormatter(FormatterInterface $f): void`
  - **Method injection:** `generate(array $data, StorageInterface $storage): bool`
  - Must throw `\RuntimeException` if `generate()` is called before a formatter is set

**Example Usage:**
```php
$report = new ReportGenerator();
$report->setFormatter(new JsonFormatter());
$report->generate(['sales' => 100, 'returns' => 5], new FileStorage());
```

---

### 🔵 Challenge 15: Service Container (Manual DI Container)

**Goal:** Build a simple IoC container from scratch.

**Instructions:**
- Create a `Container` class:
  - `bind(string $abstract, callable $factory): void` — registers a service
  - `singleton(string $abstract, callable $factory): void` — registers a shared instance
  - `make(string $abstract): mixed` — resolves and returns the service
  - Throws `\RuntimeException` if the binding is not found
- Bind the following services into the container and resolve them:
  - `LoggerInterface` → `FileLogger`
  - `MailerInterface` → `SmtpMailer`
  - `UserRegistrationService` → resolved using the container's mailer

**Example Usage:**
```php
$container = new Container();

$container->singleton(LoggerInterface::class, fn() => new FileLogger());
$container->bind(MailerInterface::class, fn() => new SmtpMailer());
$container->bind(UserRegistrationService::class, fn($c) => 
    new UserRegistrationService($c->make(MailerInterface::class))
);

$service = $container->make(UserRegistrationService::class);
$service->register("alice@example.com", "Alice");
```

> 🔑 **Key Concept:** The container is responsible for wiring dependencies — the classes themselves never call `new` on their dependencies.

---

### 🔵 Challenge 16: Full DI — Mini MVC Application

**Goal:** Apply DI throughout a layered application.

**Instructions:**
Build a mini blog system with these layers — **all dependencies injected, nothing hardcoded inside classes**:

- **Repository Layer:**
  - `PostRepositoryInterface`: `findAll(): array`, `findById(int $id): ?array`, `save(array $post): void`
  - `InMemoryPostRepository` — stores posts in a PHP array

- **Service Layer:**
  - `PostService(PostRepositoryInterface $repo)`:
    - `getAllPosts(): array`
    - `getPost(int $id): array` — throws `\RuntimeException` if not found
    - `createPost(string $title, string $body): void`

- **Controller Layer:**
  - `PostController(PostService $service, LoggerInterface $logger)`:
    - `index(): void` — lists all posts
    - `show(int $id): void` — shows one post
    - `store(string $title, string $body): void` — creates a post, logs the action

- **Wire everything** using the `Container` from Challenge 15

**Bonus:** Swap `InMemoryPostRepository` for a `JsonFilePostRepository` that reads/writes to a `.json` file — the controller and service should need **zero changes**.

---

### 🔵 Challenge 17: Auto-Wiring Container

**Goal:** Use PHP Reflection to resolve dependencies automatically.

**Instructions:**
- Extend your `Container` from Challenge 15 with an `autowire(string $class): object` method
- It should:
  - Use `ReflectionClass` to inspect the constructor
  - Automatically resolve each constructor parameter by type-hint from the container
  - Recursively autowire dependencies
  - Throw a clear exception if a primitive (non-class) parameter has no default value

**Example Usage:**
```php
$container = new Container();
$container->singleton(LoggerInterface::class, fn() => new FileLogger());
$container->singleton(MailerInterface::class, fn() => new SmtpMailer());

// No manual binding needed for UserRegistrationService!
$service = $container->autowire(UserRegistrationService::class);
$service->register("alice@example.com", "Alice");
```

> 🔑 **Key Concept:** Frameworks like Laravel's IoC container use exactly this technique under the hood.

---

## 🧪 How to Submit / Test

### Requirements
- PHP **8.1+**
- No external libraries required (unless noted)

### Running a Challenge
```bash
php challenge_01.php
```

### Suggested File Structure
```
oop-php-challenges/
├── level1/
│   ├── challenge_01_bank_account.php
│   ├── challenge_02_shapes.php
│   └── challenge_03_gradebook.php
├── level2/
│   ├── challenge_04_shape_hierarchy.php
│   ├── challenge_05_logger.php
│   └── challenge_06_cart.php
├── level3/
│   ├── challenge_07_magic_methods.php
│   ├── challenge_08_collection.php
│   └── challenge_09_events.php
└── level4/
    ├── challenge_10_singleton.php
    ├── challenge_11_factory.php
    └── challenge_12_observer.php
└── level5/
    ├── challenge_13_constructor_injection.php
    ├── challenge_14_setter_method_injection.php
    ├── challenge_15_service_container.php
    ├── challenge_16_mini_mvc.php
    └── challenge_17_autowiring.php
```

### Tips
- ✅ Write clean, typed PHP (`strict_types=1`)
- ✅ Use `declare(strict_types=1);` at the top of every file
- ✅ Handle edge cases and throw meaningful exceptions
- ✅ Comment your code where necessary
- 🚀 Bonus: write unit tests with **PHPUnit**

---

## 📊 Progress Tracker

| # | Challenge | Level | Status |
|---|-----------|-------|--------|
| 1 | Bank Account | 🟢 Beginner | ⬜ Not Started |
| 2 | Rectangle & Circle | 🟢 Beginner | ⬜ Not Started |
| 3 | Student Grade Book | 🟢 Beginner | ⬜ Not Started |
| 4 | Shape Hierarchy | 🟡 Intermediate | ⬜ Not Started |
| 5 | Logger Interface | 🟡 Intermediate | ⬜ Not Started |
| 6 | E-Commerce Cart | 🟡 Intermediate | ⬜ Not Started |
| 7 | Magic Methods | 🔴 Advanced | ⬜ Not Started |
| 8 | Generic Collection | 🔴 Advanced | ⬜ Not Started |
| 9 | Event System | 🔴 Advanced | ⬜ Not Started |
| 10 | Singleton Config | 🟣 Patterns | ⬜ Not Started |
| 11 | Factory Notifications | 🟣 Patterns | ⬜ Not Started |
| 12 | Observer Stock Watcher | 🟣 Patterns | ⬜ Not Started |
| 13 | Constructor Injection — Mailer | 🔵 DI | ⬜ Not Started |
| 14 | Setter & Method Injection — Reports | 🔵 DI | ⬜ Not Started |
| 15 | Service Container | 🔵 DI | ⬜ Not Started |
| 16 | Full DI — Mini MVC | 🔵 DI | ⬜ Not Started |
| 17 | Auto-Wiring Container | 🔵 DI | ⬜ Not Started |

---

*Happy coding! 🐘*
