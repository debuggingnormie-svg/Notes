# ShopSphere Backend: Ultimate Interview Preparation Guide

This guide is designed to help you not just *memorize* answers, but *understand* the architecture of your Spring Boot application so you can discuss it confidently.

## 🎯 Interview Strategy: The "Engineer's Mindset"

When answering technical questions, don't just give the definition. Follow this structure:
1.  **Direct Answer**: Define the concept clearly.
2.  **Context ( The "Why")**: Explain *why* it is used in modern software.
3.  **Application (The "How")**: Explain specifically *how* you implemented it in ShopSphere, citing class names or logical flows.

---

## 🏗️ Deep Dive 1: Project Architecture

### The Concept: Layered Architecture
Spring Boot applications typically follow a **Controller-Service-Repository** pattern. This separates concerns, making code testable and maintainable.

### 🗣️ How to Answer
**Interviewer:** "Can you describe the architecture of your application?"

**Your Answer:**
"I designed the application using a standard **Layered Architecture** to ensure separation of concerns and scalability.
*   **API Layer (`com.shopsphere.api.controllers`)**: I used REST Controllers like `ProductController` to handle HTTP requests. These allow for a clean interface with the Angular frontend. I focused on traversing DTOs here to avoid exposing my database entities directly.
*   **Service Layer (`com.shopsphere.api.services`)**: This is where the business logic lives. For example, my [ProductServiceImpl](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/services/impl/ProductServiceImpl.java#18-143) handles the logic of creating a product and simultaneously updating the inventory via the [InventoryService](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/services/InventoryService.java#6-21). I used `@Transactional` here to ensure data integrity.
*   **Data Access Layer (`com.shopsphere.api.repositories`)**: I used Spring Data JPA interfaces like `ProductRepository` to interact with the MySQL database. This abstraction let me perform CRUD operations without writing boilerplate SQL."

---

## 🔒 Deep Dive 2: Security & Authentication (Crucial!)

### The Concept: JWT (Stateful vs Stateless)
Traditional sessions store user data in the server's memory (Stateful). JWT (JSON Web Tokens) are **Stateless**; the token itself contains the user's identity, signed by the server.

### 🗣️ How to Answer
**Interviewer:** "How did you secure your application?"

**Your Answer:**
"I implemented **Stateless Authentication** using **Spring Security 6** and **JWTs**.
1.  **Configuration**: I created a [SecurityConfig](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/config/SecurityConfig.java#19-138) class annotated with `@EnableWebSecurity`. I disabled CSRF (since we use tokens) and configured the `SecurityFilterChain`.
2.  **The Flow**: When a user logs in via `/api/auth/login`, the [AuthController](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/controllers/AuthController.java#13-51) calls the `UserService` to validate credentials. If valid, I generate a JWT signed with a secret key.
3.  **The Filter**: I implemented a custom [JwtAuthenticationFilter](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/security/JwtAuthenticationFilter.java#19-69) that runs before every request.
    *   It intercepts the HTTP Request.
    *   It extracts the `Authorization: Bearer <token>` header.
    *   It validates the token signature.
    *   If valid, it sets the [Authentication](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/security/JwtAuthenticationFilter.java#19-69) object in the `SecurityContextHolder`.
This ensures that subsequent controllers don't need to check passwords; they just check the Security Context to know who the user is."

**Key File to Mention:** [JwtAuthenticationFilter.java](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/security/JwtAuthenticationFilter.java)

---

## 💾 Deep Dive 3: Database & JPA

### The Concept: ORM & Relationships
Object-Relational Mapping (ORM) maps Java Objects to Database Tables. You need to know how your entities relate.

### 🗣️ How to Answer
**Interviewer:** "Tell me about your database schema and entity relationships."

**Your Answer:**
"I used **Hibernate** as the JPA provider for my MySQL database.
*   **Entities**: I hav core entities like [User](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/entity/User.java#12-44), [Product](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/entity/Product.java#11-39), and `Order`.
*   **Relationships**:
    *   I used `@OneToMany` between [Product](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/entity/Product.java#11-39) and `CustomOptionGroup` because a product can have multiple customization options (like Size, Color). I set `cascade = CascadeType.ALL` so that saving a product automatically saves its options.
    *   I used `@Embedded` for the `Address` in the [User](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/entity/User.java#12-44) entity. This allows me to keep the `Address` data structure object-oriented in Java, while flattening it into simple columns in the `users` table for efficiency.
*   **Transaction Management**: I used the `@Transactional` annotation in services like `OrderService`. This is critical—if saving an Order works but saving the Order Items fails, the massive rollback ensures we don't end up with corrupt data."

---

## 📝 Top 20 "Must-Know" Questions & Answers

### 1. Spring Boot Basics
**Q: Why Spring Boot over legacy Spring?**
*   **A:** "Spring Boot minimizes configuration. It uses 'Starter' dependencies (like `spring-boot-starter-web`) to bundle standard libraries and 'Auto-Configuration' to set up beans automatically based on the classpath, saving me from writing massive XML or Java config files."

**Q: What is Dependency Injection?**
*   **A:** "It's a pattern where objects receive their dependencies rather than creating them. In `ProductController`, instead of saying `new ProductService()`, I allow Spring to 'inject' the service instance via the constructor (`@RequiredArgsConstructor`). This makes testing easy because I can inject a mock service."

### 2. REST API Design
**Q: What is the difference between `@RequestBody` and `@RequestParam`?**
*   **A:** "`@RequestBody` deserializes the entire JSON body of a POST/PUT request into a Java Object (used for `ProductRequestDTO`). `@RequestParam` extracts values from the URL query string (e.g., `?category=shoes`)."

**Q: Explain the DTO pattern.**
*   **A:** "I don't expose my Entities directly to the frontend. Entities mirror the database. DTOs (Data Transfer Objects) mirror the API contract. This prevents circular dependency issues (JSON infinite recursion) and allows me to hide fields like [password](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/config/SecurityConfig.java#128-132) from the User response."

### 3. Security
**Q: What is the role of `UserDetails` and `UserDetailsService`?**
*   **A:** "Spring Security doesn't know my [User](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/entity/User.java#12-44) entity. `UserDetailsService` is an interface I implemented to fetch my user from the DB and convert it into a `UserDetails` object that Spring Security understands (handling authorities and locking status)."

**Q: Why use `BCrypt`?**
*   **A:** "Storing passwords in plain text is a security vulnerability. `BCrypt` is a hashing algorithm that includes a 'salt', making it resistant to rainbow table attacks. verification is done by re-hashing the input and comparing it to the stored hash."

### 4. Advanced/Scenario
**Q: How do you handle exceptions?**
*   **A:** "I avoid try-catch blocks in every controller. Instead, I let RuntimeExceptions propagate up. Ideally, I would use a `@ControllerAdvice` global exception handler to catch these and return standardized JSON error responses (e.g. 404 with message 'Product not found')."

**Q: Implementing 'Add to Cart' logic.**
*   **A:** "In `CartServiceImpl`, I check if the user already has a cart. If so, I check if the item implementation exists. If it does, I update the quantity; if not, I create a new `CartItem`. All of this is transactional."

**Q: How would you scale this application?**
*   **A:** "Since my authentication is stateless (JWT), I can easily scale horizontally by running multiple instances of this backend behind a Load Balancer. I would also introduce Caching (Redis) for frequently accessed data like 'All Products' to reduce database load."
