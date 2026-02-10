# Aspect-Oriented Programming (AOP) in ShopSphere

## ❓ Is AOP used in this project?
**Yes, but implicitly.**

We have **not** defined any custom Aspects (classes annotated with `@Aspect`) in our codebase. However, we are heavily relying on Spring Framework's AOP capabilities for **Transaction Management** and **Security**.

## 🧠 How to Answer in an Interview

**Interviewer:** "Did you use AOP in your project?"

**Your Answer:**
"I didn't need to write any *custom* AOP aspects for logging or caching yet, but my project relies heavily on Spring's **Declarative AOP** for cross-cutting concerns.
Specifically, I use it in two key areas:
1.  **Transaction Management**: I use the `@Transactional` annotation in my Service layer. Spring uses AOP proxies to intercept method calls, start a database transaction before the method runs, and commit (or rollback) it after the method finishes.
2.  **Security Authorization**: I use `@PreAuthorize("hasRole('ADMIN')")` on my Controllers. Spring Security uses AOP to intercept these calls and check the `SecurityContext` for the user's authorities before allowing the code to execute."

## 🔍 Deep Dive: How it works (The "Proxy" Pattern)

When you annotate `ProductServiceImpl` with `@Service` and `@Transactional`, Spring doesn't just create an instance of your class. It creates a **Proxy** (a wrapper) around it.

1.  **The Call**: `ProductController` calls `productService.saveProduct()`.
2.  **The Interception (AOP)**: The Proxy intercepts this call.
3.  **The Advice (Before)**: The Proxy talks to the Transaction Manager -> "Open a generic Transaction".
4.  **The Execution**: The Proxy calls *your* actual `saveProduct()` method.
5.  **The Advice (After/Throw)**:
    *   If your method returns successfully, the Proxy says -> "Commit Transaction".
    *   If your method throws a RuntimeException, the Proxy says -> "Rollback Transaction".

### 📝 Code Evidence
In `ProductServiceImpl.java`:
```java
@Override
@Transactional // <--- AOP Pointcut
public ProductResponseDTO saveProduct(ProductRequestDTO productRequest) {
    // ... business logic ...
    // If this fails, the entire transaction is rolled back by the AOP proxy.
}
```

## 💡 Why is this important?
Without AOP, we would have to write this boilerplate code in *every single service method*:
```java
// WITHOUT AOP (Ugly)
public void saveProduct() {
    Transaction tx = transactionManager.begin(); // Boilerplate
    try {
        // ... business logic ...
        tx.commit(); // Boilerplate
    } catch (Exception e) {
        tx.rollback(); // Boilerplate
        throw e;
    }
}
```
AOP abstracts this "Cross-Cutting Concern" away from our business logic, keeping our code clean and readable.
