# Spring Boot Annotations & JWT Deep Dive

This document provides a comprehensive list of annotations used in the ShopSphere project and a detailed explanation of the JWT authentication flow.

---

## Part 1: Comprehensive Annotation Guide

### 1. Spring Boot & Core
| Annotation | Purpose in ShopSphere |
| :--- | :--- |
| `@SpringBootApplication` | Found in [ShopSphereApplication.java](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/ShopSphereApplication.java). It triggers auto-configuration, component scanning, and acts as the entry point. |
| `@Configuration` | Marks a class as a source of bean definitions (e.g., [SecurityConfig](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/config/SecurityConfig.java#19-138), `OpenApiConfig`). |
| `@Bean` | Indicates a method produces a Spring Bean to be managed by the Spring container (e.g., [passwordEncoder()](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/config/SecurityConfig.java#128-132)). |
| `@Component` | Generic stereotype for any Spring-managed component (e.g., [JwtUtils](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/security/JwtUtils.java#15-72), [JwtAuthenticationFilter](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/security/JwtAuthenticationFilter.java#19-69)). |
| `@Service` | Specialization of `@Component` for the Service Layer (e.g., [ProductServiceImpl](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/services/impl/ProductServiceImpl.java#18-143)). |
| `@Value` | (If used) Injects values from `application.properties`. |

### 2. Spring Web (REST Controllers)
| Annotation | Purpose in ShopSphere |
| :--- | :--- |
| `@RestController` | Combines `@Controller` and `@ResponseBody`. Used in all controllers (e.g., [ProductController](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/controllers/ProductController.java#12-131)) to return JSON. |
| `@RequestMapping` | Maps a base URL path to a controller (e.g., `@RequestMapping("/api/products")`). |
| `@GetMapping`, `@PostMapping` | Maps HTTP GET/POST requests to specific methods. |
| `@PutMapping`, `@DeleteMapping` | Maps HTTP PUT/DELETE requests. |
| `@PathVariable` | Extracts values from the URL path (e.g., `/api/products/{id}`). |
| `@RequestBody` | Maps the HTTP request body (JSON) to a Java object (DTO). |
| `@RequestParam` | Extracts query parameters (e.g., `?category=shoes`). |
| `@CrossOrigin` | Enables CORS (Cross-Origin Resource Sharing) to allow the Angular frontend to call the API. |
| `@RequestPart` | Used for `multipart/form-data` requests (file uploads + JSON). |
| `@RestControllerAdvice` | Found in [GlobalExceptionHandler](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/exceptions/GlobalExceptionHandler.java#13-48). It allows handling exceptions globally across all controllers. |
| `@ExceptionHandler` | Defines a method to handle specific exceptions (e.g., [RuntimeException](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/exceptions/GlobalExceptionHandler.java#16-26)). |

### 3. Spring Security
| Annotation | Purpose in ShopSphere |
| :--- | :--- |
| `@EnableWebSecurity` | Enables Spring Security’s web support in [SecurityConfig](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/config/SecurityConfig.java#19-138). |
| `@EnableMethodSecurity` | Enables `@PreAuthorize` to be used on methods. |
| `@PreAuthorize` | Restricts access to specific methods based on roles (e.g., `@PreAuthorize("hasRole('ADMIN')")`). |

### 4. Spring Data JPA (Database)
| Annotation | Purpose in ShopSphere |
| :--- | :--- |
| `@Entity` | Marks a class as a database entity (e.g., [Product](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/entity/Product.java#11-39), [User](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/entity/User.java#12-44)). |
| `@Table` | Specifies the table name in the database. |
| `@Id` | Marks the primary key field. |
| `@GeneratedValue` | Configures the way the primary key is generated (e.g., `GenerationType.IDENTITY`). |
| `@Column` | Configures column properties (name, nullable, length, unique). |
| `@OneToMany` | Defines a one-to-many relationship (Product -> CustomOptionGroups). |
| `@ManyToOne` | Defines the inverse relationship (if used). |
| `@JoinColumn` | Specifies the foreign key column. |
| `@Embedded` | Embeds a value type object (e.g., `Address`) into the entity's table. |
| `@Enumerated` | Maps a Java Enum (`UserRole`) to a database column (usually as a String). |
| `@Transactional` | Ensures a method runs within a database transaction (all or nothing). |

### 5. Lombok (Boilerplate Reduction)
| Annotation | Purpose in ShopSphere |
| :--- | :--- |
| `@Data` | Generates Getters, Setters, `toString`, `equals`, and `hashCode`. Used in Entities and DTOs. |
| `@Builder` | Implements the Builder pattern for object creation. |
| `@NoArgsConstructor` | Generates a no-args constructor (required by JPA and JSON deserializers). |
| `@AllArgsConstructor` | Generates a constructor with one argument for every field. |
| `@RequiredArgsConstructor` | Generates a constructor for `final` fields. used for **Dependency Injection**. |
| `@Slf4j` | Adds a generic [log](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/controllers/AuthController.java#32-49) object (Simple Logging Facade for Java) for logging. |

---

## Part 2: JWT Authentication Deep Dive

### 🔑 The Secret Key
*   **Location**: [JwtUtils.java](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/security/JwtUtils.java)
*   **Definition**: `private static final String SECRET = "your_very_secret_key...";`
*   **Usage**: Is is used to **Sign** (Hash) the token. It is **NOT** used for encryption.
    *   *Note for Interview*: "In this project, the key is hardcoded for simplicity, but in a real production environment, I would store this in an environment variable or a secret manager."

### 🛡️ Algorithm & Technique
*   **Technique**: **Hashing** (HMAC - Hash-based Message Authentication Code).
    *   **Crucial Distinction**: The token is **Encoded** (Base64Url), not Encrypted. Theoretically simply using a Base64 decoder can see the payload.
    *   **Security**: The security comes from the **Signature**. The signature is generated using `Header + Payload + Secret Key`. If a hacker changes the payload (e.g., changes "User" to "Admin"), the signature won't match because they don't have the Secret Key to generate a new valid signature.
*   **Algorithm**: `SignatureAlgorithm.HS256` (HMAC using SHA-256).

### 🔄 The Detailed Flow

#### 1. Login (Token Generation)
**Trigger**: User sends POST request to `/api/auth/login` with Email/Password.

1.  **Authenticate**: [AuthController](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/controllers/AuthController.java#13-51) calls `UserService.authenticate()`.
2.  **Verify Password**: `AuthenticationManager` (or manual check) checks the raw password against the **BCrypt Encrypted** password in the database.
3.  **Generate Token**: If valid, `JwtUtils.generateToken(email)` is called.
4.  **Builder Pattern**:
    *   **Subject**: Sets `email` as the subject.
    *   **IssuedAt**: Current time.
    *   **Expiration**: Current time + 24 hours.
    *   **Sign**: `signWith(key, HS256)` -> This creates the cryptographic signature.
5.  **Return**: The signed JWT string is returned to the client.

#### 2. Request Validation (Token Verification)
**Trigger**: Client sends a request to a protected route (e.g., `GET /api/orders`) with header: `Authorization: Bearer <token>`.

1.  **Interception**: [JwtAuthenticationFilter](file:///d:/zFinal%20Evaluation/ShopSphere_03/backend/src/main/java/com/shopsphere/api/security/JwtAuthenticationFilter.java#19-69) intercepts the request *before* it reaches the controller.
2.  **Extraction**: It extracts the string after "Bearer ".
3.  **User Extraction**: It calls `jwtUtils.extractUsername(token)`.
    *   *Internally*: This parses the token. If the signature is invalid (key doesn't match), the library throws an exception immediately.
4.  **Context Check**: It checks `SecurityContextHolder` to see if the user is already authenticated.
5.  **Validation**: It calls `jwtUtils.validateToken()`.
    *   Checks if username matches.
    *   Checks if token is expired (`expirationDate.before(now)`).
6.  **Authorization**: If valid, it loads `UserDetails` from the database and creates a `UsernamePasswordAuthenticationToken`.
7.  **Set Context**: This token is set in the `SecurityContext`.
8.  **Proceed**: The request proceeds to the Controller. The Controller now knows who the user is.

### 🖼️ Simple Diagram
```mermaid
sequenceDiagram
    participant Client
    participant Filter as JwtAuthFilter
    participant Controller as Auth/Product Controller
    participant Utils as JwtUtils
    participant DB

    Note over Client, DB: Login Flow
    Client->>Controller: POST /login (email, pass)
    Controller->>DB: Validate Credentials
    DB-->>Controller: User Found & Pass Match
    Controller->>Utils: generateToken(email)
    Utils-->>Controller: Returns JWT (HS256 Signed)
    Controller-->>Client: 200 OK { token: "ey..." }

    Note over Client, DB: Protected Request Flow
    Client->>Filter: GET /orders (Auth: Bearer ey...)
    Filter->>Utils: extractUsername(token)
    Utils-->>Filter: "user@example.com" (if sig valid)
    Filter->>Utils: validateToken()
    Utils-->>Filter: true
    Filter->>Filter: Set SecurityContext
    Filter->>Controller: Forward Request
    Controller-->>Client: 200 OK (Order Data)
```
