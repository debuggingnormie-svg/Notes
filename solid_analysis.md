# SOLID Principles in ShopSphere

This document explains the SOLID principles and demonstrates how they are implemented in the **ShopSphere** project.

## 1. Single Responsibility Principle (SRP)
**Definition:** A class should have only one reason to change, meaning it should have only one job or responsibility.

**Implementation in ShopSphere:**
*   **Controllers (e.g., `OrderController`):**
    *   **Responsibility:** Handling HTTP requests, parsing input (DTOs), and returning HTTP responses.
    *   **Delegation:** They delegated all business logic to Services. They do *not* perform business rules or database queries directly.
    *   *Example:* `OrderController.createOrder` merely accepts the request and calls `orderService.createOrder`.
*   **Services (e.g., `OrderServiceImpl`):**
    *   **Responsibility:** Execution of business logic (validations, calculations, coordinating transaction).
    *   *Example:* `OrderServiceImpl.createOrder` calculates the total price, validates stock, saves the order, and clears the cart.
*   **Repositories (e.g., `OrderRepository`):**
    *   **Responsibility:** Data access and persistence only.

## 2. Open/Closed Principle (OCP)
**Definition:** Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.

**Implementation in ShopSphere:**
*   **Service Interfaces:** The project uses interfaces for services (e.g., `OrderService`) and separate implementation classes (e.g., `OrderServiceImpl`).
    *   *Why it's OCP:* If you needed to add a different order processing logic (e.g., for a "Holiday Sale" event with different rules), you could create a new class `HolidayOrderServiceImpl` implementing `OrderService`. The `OrderController` would not need to change because it depends on the *interface*, not the specific class.
    *   *Code:* `public class OrderController { private final OrderService orderService; ... }`

## 3. Liskov Substitution Principle (LSP)
**Definition:** Objects of a superclass should be replaceable with objects of its subclasses without breaking the application.

**Implementation in ShopSphere:**
*   **Interface Implementation:** `OrderServiceImpl` implements `OrderService`.
    *   Anywhere `OrderService` is used (like in `OrderController`), `OrderServiceImpl` can be used without the controller knowing the difference.
    *   The implementation adheres to the contract defined by the interface (returning `OrderResponseDTO`, handling exceptions appropriately).

## 4. Interface Segregation Principle (ISP)
**Definition:** Clients should not be forced to depend on interfaces they do not use.

**Implementation in ShopSphere:**
*   **Focused Services:**
    *   `OrderService` only contains methods related to orders (`createOrder`, `getOrders`).
    *   `UserService` only contains methods related to users (`register`, `login`).
    *   *Counter-example (Anti-pattern):* If we had a single massive `ShopService` interface handling orders, users, *and* products, the `OrderController` would depend on methods it doesn't need (like `addProduct`). By splitting them, we follow ISP.
*   **DTOs:** The project uses specific DTOs for specific actions (`OrderRequestDTO`, `RegisterRequestDTO`), ensuring endpoints only receive the data they actually need.

## 5. Dependency Inversion Principle (DIP)
**Definition:** High-level modules should not depend on low-level modules. Both should depend on abstractions.

**Implementation in ShopSphere:**
*   **Dependency Injection:** Reflected throughout the Spring Boot architecture.
    *   *High-level:* `OrderController`
    *   *Abstraction:* `OrderService` (Interface)
    *   *Low-level:* `OrderServiceImpl`
*   **The Code:**
    ```java
    // OrderController.java
    public class OrderController {
        // Depends on the Interface (Abstraction), NOT OrderServiceImpl
        private final OrderService orderService; 

        // Spring injects the valid implementation at runtime
        public OrderController(OrderService orderService) {
            this.orderService = orderService;
        }
    }
    ```
    This allows you to swap out `OrderServiceImpl` for a mock implementation during testing without changing valid code in the Controller.
