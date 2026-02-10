# Order & Delivery Flow: Line-by-Line Code Explanation

This document provides a detailed breakdown of how orders are fetched, how their status is updated, and how delivery logistics are handled in the backend.

---

## 1. Fetching Orders (Admin vs User)

**File:** `OrderController.java`
**Method:** `getOrders(@RequestParam(required = false) Long userId)`

### The Code & Explanation

```java
@GetMapping
public ResponseEntity<List<OrderResponseDTO>> getOrders(@RequestParam(required = false) Long userId) {
    // 1. Get Authentication Object from Security Context
    org.springframework.security.core.Authentication authentication = org.springframework.security.core.context.SecurityContextHolder
            .getContext().getAuthentication();

    // 2. Check if the current user has ADMIN role
    boolean isAdmin = authentication.getAuthorities().stream()
            .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));

    // 3. User Flow (Not Admin)
    if (!isAdmin) {
        String email = authentication.getName(); // Extract email from JWT subject
        // Fetch User entity to get the ID
        User user = userService.findByEmail(email)
                .orElseThrow(() -> new RuntimeException("User not found: " + email));
        log.info("Fetching orders for customer: {}", email);
        // Fetch ONLY orders belonging to this user
        return ResponseEntity.ok(orderService.getOrdersByUserId(user.getId()));
    }

    // 4. Admin Flow
    log.info("Admin fetching all orders");
    // Fetch ALL orders in the system
    return ResponseEntity.ok(orderService.getAllOrders());
}
```

**Key Interview Points:**
*   **Security Context**: We don't trust the client to tell us who they are. We get the identity from `SecurityContextHolder`, which was populated by the JWT Filter.
*   **Role-Based Logic**: The same endpoint behaves differently for Admins (sees everything) vs Users (sees only their own data).

---

## 2. Updating Order Status

**File:** `OrderController.java` & `OrderServiceImpl.java`
**Method:** `updateOrderStatus`

### Controller Logic
```java
@PutMapping("/{id}/status")
@PreAuthorize("hasRole('ADMIN')") // Security: Only Admins can change status
public ResponseEntity<OrderResponseDTO> updateOrderStatus(@PathVariable Long id,
        @RequestBody com.shopsphere.api.dto.requestDTO.OrderStatusUpdateRequestDTO request) {
    log.info("Updating status for order ID: {} to {}", id, request.getStatus());
    // Delegate to Service
    return ResponseEntity.ok(orderService.updateOrderStatus(id, request.getStatus()));
}
```

### Service Logic (`OrderServiceImpl.java`)
```java
@Override
@Transactional // Transactional ensures database integrity
public OrderResponseDTO updateOrderStatus(Long id, OrderStatus status) {
    // 1. Fetch Order from DB
    Order order = orderRepository.findById(id)
            .orElseThrow(() -> new RuntimeException("Order not found"));

    // 2. Validation Rule: Prevent using this method for Cancellations
    if (status == OrderStatus.Cancelled) {
        throw new RuntimeException("Use cancelOrder to cancel orders.");
    }

    // 3. Update the status in the Entity
    order.setStatus(status);

    // 4. Save to DB
    Order savedOrder = orderRepository.save(order);

    // 5. Return DTO
    return OrderResponseDTO.fromEntity(savedOrder);
}
```

**Key Interview Points:**
*   **Encapsulation**: The Controller is thin; it handles the HTTP request and Security check. The Service handles the business rule ("Don't use this for cancellations").
*   **`@Transactional`**: Even though `save()` is atomic, marking the method transactional is good practice for future extensibility (e.g., if we added email notifications here).

---

## 3. Updating Delivery Logistics

**File:** `DeliveryController.java` & `DeliveryServiceImpl.java`
**Method:** `updateLogistics`

Here, we effectively "hand over" the order from `OrderService` to `DeliveryService`.

### Controller Logic (`DeliveryController.java`)
```java
@PutMapping("/{orderId}/logistics")
@PreAuthorize("hasRole('ADMIN')") // Only Admin/Logistics Manager can update this
public ResponseEntity<OrderResponseDTO> updateLogistics(@PathVariable Long orderId,
        @RequestBody LogisticsInfoRequestDTO request) {
    log.info("Updating logistics for order ID: {}", orderId);
    return ResponseEntity.ok(deliveryService.updateLogistics(orderId, request));
}
```

### Service Logic (`DeliveryServiceImpl.java`)
```java
@Override
@Transactional
public OrderResponseDTO updateLogistics(Long orderId, LogisticsInfoRequestDTO request) {
    // 1. Find the Order
    Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new RuntimeException("Order not found"));

    // 2. Initialize LogisticsInfo if null (Lazy Initialization)
    if (order.getLogistics() == null) {
        order.setLogistics(new LogisticsInfo());
    }

    // 3. Update Logistics Fields
    order.getLogistics().setCarrier(request.getCarrier());
    order.getLogistics().setTrackingId(request.getTrackingId());
    order.getLogistics().setCurrentLocation(request.getCurrentLocation());

    // 4. Smart Status Update
    // If the order was just "Placed", adding logistics implies it is now "Shipped"
    if (order.getStatus() == OrderStatus.Placed) {
        order.setStatus(OrderStatus.Shipped);
    }

    // 5. Save Order (Updates both Order and embedded/related Logistics info)
    Order savedOrder = orderRepository.save(order);
    return OrderResponseDTO.fromEntity(savedOrder);
}
```

**Key Interview Points:**
*   **Separation of Concerns**: `DeliveryService` handles logistics-specific logic, keeping `OrderService` from becoming a "God Class".
*   **Side Effects**: Updating logistics *implicitly* updates the Order Status to `Shipped`. This is a business rule implemented in the Service layer.
*   **Defensive Coding**: Checking `if (order.getLogistics() == null)` prevents NullPointerExceptions.

---

## Summary of the Flow

1.  **User Places Order**: `OrderService` creates it with status `Placed`.
2.  **Admin Reviews**: Admin calls `getOrders`, sees the new order.
3.  **Admin Ships**:
    *   Admin calls `DeliveryController.updateLogistics`.
    *   `DeliveryService` adds tracking info.
    *   `DeliveryService` auto-updates status to `Shipped`.
4.  **Admin Updates**: For further updates (e.g., "Out for Delivery", "Delivered"), Admin calls `OrderController.updateOrderStatus`.
