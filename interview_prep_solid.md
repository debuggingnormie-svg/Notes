# SOLID Principles: Interview Script

Here is a structured way to explain how you applied SOLID principles in your ShopSphere project during an interview.

## 1. Single Responsibility Principle (SRP)
**Concept:** "A class should have one, and only one, reason to change."

**How to say it:**
> "In my code, I made sure to separate the responsibility of handling HTTP requests from the business logic. For example, my `OrderController` is strictly for receiving the request and sending a response. It delegates all the actual work—like calculating totals, validating stock, and saving to the database—to the `OrderService`. This means if the business rules change, I only touch the Service. If the API contract changes, I only touch the Controller."

**Show them this code:**
*   **Controller:** `OrderController.java` (lines 25-29) - Just calls `createOrder`.
*   **Service:** `OrderServiceImpl.java` (lines 41-106) - Does the heavy lifting.

---

## 2. Open/Closed Principle (OCP)
**Concept:** "Software entities should be open for extension, but closed for modification."

**How to say it:**
> "I designed my system using interfaces for all my services. For instance, I have an `OrderService` interface. If we ever needed to implement a different order processing flow—say, for a special 'B2B Wholesale' order—I could create a `WholesaleOrderServiceImpl` that implements the same interface. The `OrderController` wouldn't need to change a single line of code because it relies on the interface, not the specific implementation."

**Show them this code:**
*   **Interface:** `OrderService.java` (lines 9-19) - Defines the contract.
*   **Implementation:** `OrderServiceImpl.java` (line 31) - `implements OrderService`.

---

## 3. Liskov Substitution Principle (LSP)
**Concept:** "Subtypes must be substitutable for their base types."

**How to say it:**
> "This principle ensures that my application behaves correctly regardless of which implementation I use. Because `OrderServiceImpl` faithfully implements the contracts defined in `OrderService`—returning the expected `OrderResponseDTO` and throwing standard exceptions when data is missing—I can swap it out or mock it during testing without breaking the application logic that depends on `OrderService`."

**Show them this code:**
*   **Logic:** `OrderServiceImpl.java` (lines 110-113) - The `getOrdersByUserId` method returns exactly what the interface promises, ensuring reliability.

---

## 4. Interface Segregation Principle (ISP)
**Concept:** "Clients should not be forced to depend on interfaces they do not use."

**How to say it:**
> "I avoided creating a massive, monolithic 'ShopService' that handles everything. instead, I broke my logic down into focused interfaces: `UserService` for user management, `OrderService` for orders, and `ProductService` for products. This prevents my `OrderController` from being cluttered with unrelated methods like `registerUser` or `addProduct`, keeping my dependencies clean and minimal."

**Show them this code:**
*   **Separation:** `UserService.java` vs `OrderService.java` - Distinct interfaces with distinct methods.

### Specific Example: Separation of OrderController and DeliveryController

**Question:** "Why did you separate OrderController and DeliveryController?"

**Answer (using SRP & ISP):**
> "I separated them to follow the **Single Responsibility Principle**.
>
> *   **OrderController** is responsible for the **Transactional** lifecycle: creating an order, browsing history, and cancelling orders. It answers 'What did the user buy?'.
> *   **DeliveryController** is responsible for the **Fulfillment** lifecycle: updating tracking numbers, assigning carriers, and handling logistics status. It answers 'Where is the package now?'.
>
> By separating them, I ensure that changes to logistics integration (like adding a new shipping provider) don't risk breaking the order placement logic. It also keeps my API endpoints clean and organized by domain."

---

## 5. Dependency Inversion Principle (DIP)
**Concept:** "Depend on abstractions, not on concretions."

**How to say it:**
> "In my `OrderController`, I don't instantiate `OrderServiceImpl` directly using the `new` keyword. Instead, I inject the `OrderService` interface via the constructor. This is Dependency Injection in action. It means my high-level policy (the Controller) depends on an abstraction (the Interface), which decouples my code and makes unit testing much easier because I can easily inject a mock service."

**Show them this code:**
*   **Controller:** `OrderController.java` (lines 22-23) - `private final OrderService orderService;` (Interface reference, not class).

---

## Testing: JUnit & Mockito Explained

**Concept:** "How do I ensure my code works without breaking things?"

**How to say it:**
> "I use **JUnit 5** for defining tests and **Mockito** for isolating the component I'm testing. In `OrderControllerTest`, I wanted to test the Controller logic *without* actually hitting the database or running complex service logic. I used Mockito to create 'fake' versions of my services."

**Key Annotations Used (Refer to `OrderControllerTest.java`):**

1.  **`@ExtendWith(MockitoExtension.class)`** (Line 32)
    *   **Purpose:** Tells JUnit to enable Mockito. It initializes all the `@Mock` and `@InjectMocks` fields before running the tests.

2.  **`@Mock`** (Lines 35, 38)
    *   **Purpose:** Creates a "dummy" version of a dependency (like `OrderService`).
    *   **Why:** We don't want the *real* `OrderService` because that would talk to the database. We just want an object that *looks* like `OrderService` but does exactly what we tell it to do.

3.  **`@InjectMocks`** (Line 47)
    *   **Purpose:** Creates an instance of the class we are testing (`OrderController`) and injects the `@Mock` objects into it.
    *   **Why:** This automatically wires up `OrderController` with the fake `OrderService` so we don't have to do it manually.

4.  **`@BeforeEach`** (Line 53)
    *   **Purpose:** Runs before *every single test method*.
    *   **Why:** I use it to reset the test data (like creating a fresh `OrderRequestDTO`) so that one test doesn't accidentally affect another.

5.  **`@Test`** (Lines 66, 79, 98)
    *   **Purpose:** Marks a method as a test case so JUnit knows to run it.

6.  **`when(...).thenReturn(...)`** (Line 68)
    *   **Purpose:** "Training" the mock.
    *   **Meaning:** "When `orderService.createOrder` is called with any `OrderRequestDTO`, return this specific `orderResponse` object immediately."

7.  **`verify(...)`** (Line 76)
    *   **Purpose:** Verification.
    *   **Meaning:** "Check to make sure that `orderService.createOrder` was actually called exactly once."
