# 🍕 Food Delivery Platform - LLD Interview Solution

## 📋 Problem Statement

Design a food delivery system where users can:
- Browse restaurants
- Place orders
- Track order status
- Rate restaurants and food

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Order flow? (Place → Confirm → Prepare → Out for delivery → Delivered)
2. Multiple items per order?
3. Delivery tracking?
4. Payment integration?
5. Restaurant availability?

**Functional Requirements:**
- Search restaurants
- View menu
- Add items to cart
- Place order
- Track order
- Rate order

**Non-Functional:**
- Real-time order updates
- Handle concurrent orders

---

### Step 2: Entity Design

**Entities:**

1. **Restaurant**
   - ID, Name, Cuisine, Location, Rating, IsOpen

2. **MenuItem**
   - ID, RestaurantID, Name, Price, Description, IsAvailable

3. **Order**
   - ID, UserID, RestaurantID, Status, TotalAmount, CreatedAt

4. **OrderItem**
   - ID, OrderID, MenuItemID, Quantity, Price

5. **OrderStatus**
   - ID, OrderID, Status, Timestamp

**Enums:**
- OrderStatus: PLACED, CONFIRMED, PREPARING, OUT_FOR_DELIVERY, DELIVERED, CANCELLED

---

### Step 3: Service & Pattern Design

**Main Service: OrderService**

**Key Methods:**
- `SearchRestaurants(location, cuisine)` - Search
- `GetMenu(restaurantID)` - Get menu
- `PlaceOrder(userID, restaurantID, items)` - Place order
- `UpdateOrderStatus(orderID, status)` - Update status
- `TrackOrder(orderID)` - Track order
- `CancelOrder(orderID)` - Cancel order

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"time"
)

type OrderStatus string

const (
	PLACED            OrderStatus = "PLACED"
	CONFIRMED         OrderStatus = "CONFIRMED"
	PREPARING         OrderStatus = "PREPARING"
	OUT_FOR_DELIVERY  OrderStatus = "OUT_FOR_DELIVERY"
	DELIVERED         OrderStatus = "DELIVERED"
	CANCELLED         OrderStatus = "CANCELLED"
)

type Restaurant struct {
	ID       string
	Name     string
	Cuisine  string
	Location string
	Rating   float64
	IsOpen   bool
}

type MenuItem struct {
	ID           string
	RestaurantID string
	Name         string
	Price        float64
	Description  string
	IsAvailable  bool
}

type Order struct {
	ID           string
	UserID       string
	RestaurantID string
	Status       OrderStatus
	TotalAmount  float64
	CreatedAt    time.Time
	Items        []*OrderItem
}

type OrderItem struct {
	ID         string
	OrderID    string
	MenuItemID string
	Quantity   int
	Price      float64
}

type OrderService struct {
	orderRepo     OrderRepository
	restaurantRepo RestaurantRepository
	menuRepo      MenuRepository
	itemRepo      OrderItemRepository
	
	orderLocks   map[string]*sync.Mutex
	locksMutex   sync.Mutex
}

func NewOrderService(
	orderRepo OrderRepository,
	restaurantRepo RestaurantRepository,
	menuRepo MenuRepository,
	itemRepo OrderItemRepository,
) *OrderService {
	return &OrderService{
		orderRepo:     orderRepo,
		restaurantRepo: restaurantRepo,
		menuRepo:      menuRepo,
		itemRepo:      itemRepo,
		orderLocks:   make(map[string]*sync.Mutex),
	}
}

func (s *OrderService) getOrderLock(orderID string) *sync.Mutex {
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.orderLocks[orderID]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.orderLocks[orderID] = lock
	return lock
}

// PlaceOrder places an order
func (s *OrderService) PlaceOrder(
	userID, restaurantID string,
	items map[string]int, // menuItemID -> quantity
) (*Order, error) {
	// Verify restaurant is open
	restaurant, err := s.restaurantRepo.GetByID(restaurantID)
	if err != nil {
		return nil, err
	}
	
	if !restaurant.IsOpen {
		return nil, errors.New("restaurant is closed")
	}
	
	// Validate items and calculate total
	totalAmount := 0.0
	orderItems := []*OrderItem{}
	
	for menuItemID, quantity := range items {
		if quantity <= 0 {
			continue
		}
		
		menuItem, err := s.menuRepo.GetByID(menuItemID)
		if err != nil {
			return nil, fmt.Errorf("menu item %s not found", menuItemID)
		}
		
		if menuItem.RestaurantID != restaurantID {
			return nil, errors.New("item does not belong to restaurant")
		}
		
		if !menuItem.IsAvailable {
			return nil, fmt.Errorf("item %s is not available", menuItem.Name)
		}
		
		itemTotal := menuItem.Price * float64(quantity)
		totalAmount += itemTotal
		
		orderItem := &OrderItem{
			ID:         generateID(),
			MenuItemID: menuItemID,
			Quantity:   quantity,
			Price:      menuItem.Price,
		}
		orderItems = append(orderItems, orderItem)
	}
	
	if len(orderItems) == 0 {
		return nil, errors.New("order must have at least one item")
	}
	
	// Create order
	order := &Order{
		ID:           generateID(),
		UserID:       userID,
		RestaurantID: restaurantID,
		Status:       PLACED,
		TotalAmount:  totalAmount,
		CreatedAt:    time.Now(),
		Items:        orderItems,
	}
	
	if err := s.orderRepo.Create(order); err != nil {
		return nil, err
	}
	
	// Create order items
	for _, item := range orderItems {
		item.OrderID = order.ID
		if err := s.itemRepo.Create(item); err != nil {
			return nil, err
		}
	}
	
	return order, nil
}

// UpdateOrderStatus updates order status
func (s *OrderService) UpdateOrderStatus(orderID string, status OrderStatus) error {
	lock := s.getOrderLock(orderID)
	lock.Lock()
	defer lock.Unlock()
	
	order, err := s.orderRepo.GetByID(orderID)
	if err != nil {
		return err
	}
	
	// Validate status transition
	if !s.isValidStatusTransition(order.Status, status) {
		return errors.New("invalid status transition")
	}
	
	order.Status = status
	return s.orderRepo.Update(order)
}

// isValidStatusTransition validates status transition
func (s *OrderService) isValidStatusTransition(current, new OrderStatus) bool {
	validTransitions := map[OrderStatus][]OrderStatus{
		PLACED:           {CONFIRMED, CANCELLED},
		CONFIRMED:        {PREPARING, CANCELLED},
		PREPARING:        {OUT_FOR_DELIVERY, CANCELLED},
		OUT_FOR_DELIVERY: {DELIVERED},
		DELIVERED:        {},
		CANCELLED:        {},
	}
	
	allowed, exists := validTransitions[current]
	if !exists {
		return false
	}
	
	for _, status := range allowed {
		if status == new {
			return true
		}
	}
	
	return false
}

// TrackOrder returns current order status
func (s *OrderService) TrackOrder(orderID string) (*Order, error) {
	return s.orderRepo.GetByID(orderID)
}

// CancelOrder cancels an order
func (s *OrderService) CancelOrder(orderID string) error {
	return s.UpdateOrderStatus(orderID, CANCELLED)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type OrderRepository interface {
	Create(order *Order) error
	GetByID(id string) (*Order, error)
	GetByUserID(userID string) []*Order
	Update(order *Order) error
}

type RestaurantRepository interface {
	GetByID(id string) (*Restaurant, error)
	SearchByLocation(location string) []*Restaurant
}

type MenuRepository interface {
	GetByID(id string) (*MenuItem, error)
	GetByRestaurantID(restaurantID string) []*MenuItem
}

type OrderItemRepository interface {
	Create(item *OrderItem) error
	GetByOrderID(orderID string) []*OrderItem
}
```

---

## 🎯 Interview Presentation Tips

1. **Status Management**: "I validate status transitions to prevent invalid states"
2. **Order Validation**: "I verify restaurant is open and items are available"
3. **Concurrency**: "I use per-order locks for status updates"
4. **Order Flow**: "Order progresses through defined states"

---

## 💡 Key Design Decisions

- **Status Machine**: Enforce valid status transitions
- **Item Validation**: Check availability before ordering
- **Restaurant Availability**: Verify restaurant is open
- **Order Locking**: Prevent concurrent status updates
