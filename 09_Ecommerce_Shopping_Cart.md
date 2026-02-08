# 🛒 Microservices-based E-Commerce Cart System - LLD Interview Solution

## 📋 Problem Statement

Design a shopping cart system where users can:
- Add/remove items from cart
- Update item quantities
- Apply coupons/discounts
- Checkout cart
- Save cart for later

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Cart persistence? (Session-based or user-based?)
2. Cart expiry? (How long to keep cart?)
3. Inventory check? (Real-time or at checkout?)
4. Multiple carts? (Save for later vs active cart?)
5. Price updates? (What if price changes after adding?)

**Functional Requirements:**
- Add item to cart
- Remove item from cart
- Update item quantity
- Apply coupon code
- View cart
- Clear cart
- Checkout cart
- Save cart for later

**Non-Functional:**
- Fast cart operations
- Handle concurrent updates
- Cart expiry management

---

### Step 2: Entity Design

**Entities:**

1. **Cart**
   - ID, UserID, Status, CreatedAt, UpdatedAt, ExpiresAt

2. **CartItem**
   - ID, CartID, ProductID, Quantity, Price, Subtotal

3. **Product**
   - ID, Name, Price, Stock, Category

4. **Coupon**
   - ID, Code, DiscountType, DiscountValue, MinPurchase, ExpiresAt

**Enums:**
- CartStatus: ACTIVE, SAVED, CHECKED_OUT, EXPIRED
- DiscountType: PERCENTAGE, FIXED_AMOUNT

---

### Step 3: Service & Pattern Design

**Main Service: CartService**

**Key Methods:**
- `AddItem(cartID, productID, quantity)` - Add item
- `RemoveItem(cartID, itemID)` - Remove item
- `UpdateQuantity(cartID, itemID, quantity)` - Update quantity
- `ApplyCoupon(cartID, couponCode)` - Apply coupon
- `GetCart(cartID)` - Get cart with items
- `CalculateTotal(cartID)` - Calculate total
- `Checkout(cartID)` - Checkout cart
- `SaveCart(cartID)` - Save cart for later

**Design Patterns:**
- **Repository Pattern**: Data access
- **Strategy Pattern**: Different discount strategies
- **Factory Pattern**: Cart creation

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

type CartStatus string

const (
	ACTIVE     CartStatus = "ACTIVE"
	SAVED      CartStatus = "SAVED"
	CHECKED_OUT CartStatus = "CHECKED_OUT"
	EXPIRED    CartStatus = "EXPIRED"
)

type DiscountType string

const (
	PERCENTAGE   DiscountType = "PERCENTAGE"
	FIXED_AMOUNT DiscountType = "FIXED_AMOUNT"
)

type Cart struct {
	ID          string
	UserID      string
	Status      CartStatus
	CreatedAt   time.Time
	UpdatedAt   time.Time
	ExpiresAt   time.Time
	CouponCode  string
	Discount    float64
	Subtotal    float64
	Total       float64
}

type CartItem struct {
	ID        string
	CartID    string
	ProductID string
	Quantity  int
	Price     float64
	Subtotal  float64
}

type Product struct {
	ID       string
	Name     string
	Price    float64
	Stock    int
	Category string
}

type Coupon struct {
	ID            string
	Code          string
	DiscountType  DiscountType
	DiscountValue float64
	MinPurchase   float64
	ExpiresAt     time.Time
	IsActive      bool
}

type CartService struct {
	cartRepo    CartRepository
	itemRepo    CartItemRepository
	productRepo ProductRepository
	couponRepo  CouponRepository
	
	cartLocks   map[string]*sync.Mutex
	locksMutex  sync.Mutex
	
	cartExpiryDuration time.Duration
}

func NewCartService(
	cartRepo CartRepository,
	itemRepo CartItemRepository,
	productRepo ProductRepository,
	couponRepo CouponRepository,
) *CartService {
	return &CartService{
		cartRepo:           cartRepo,
		itemRepo:           itemRepo,
		productRepo:        productRepo,
		couponRepo:         couponRepo,
		cartLocks:          make(map[string]*sync.Mutex),
		cartExpiryDuration: 7 * 24 * time.Hour, // 7 days
	}
}

func (s *CartService) getCartLock(cartID string) *sync.Mutex {
	s.locksMutex.Lock()
	defer s.locksMutex.Unlock()
	
	if lock, exists := s.cartLocks[cartID]; exists {
		return lock
	}
	
	lock := &sync.Mutex{}
	s.cartLocks[cartID] = lock
	return lock
}

// GetOrCreateCart gets existing cart or creates new one
func (s *CartService) GetOrCreateCart(userID string) (*Cart, error) {
	cart := s.cartRepo.GetActiveCartByUser(userID)
	
	if cart == nil {
		cart = &Cart{
			ID:        generateID(),
			UserID:    userID,
			Status:    ACTIVE,
			CreatedAt: time.Now(),
			UpdatedAt: time.Now(),
			ExpiresAt: time.Now().Add(s.cartExpiryDuration),
		}
		
		if err := s.cartRepo.CreateCart(cart); err != nil {
			return nil, err
		}
	}
	
	return cart, nil
}

// AddItem adds item to cart
func (s *CartService) AddItem(cartID, productID string, quantity int) error {
	if quantity <= 0 {
		return errors.New("quantity must be positive")
	}
	
	// Acquire lock
	lock := s.getCartLock(cartID)
	lock.Lock()
	defer lock.Unlock()
	
	// Get cart
	cart, err := s.cartRepo.GetCartByID(cartID)
	if err != nil {
		return err
	}
	
	if cart.Status != ACTIVE {
		return errors.New("cart is not active")
	}
	
	// Get product
	product, err := s.productRepo.GetProductByID(productID)
	if err != nil {
		return errors.New("product not found")
	}
	
	// Check stock
	if product.Stock < quantity {
		return errors.New("insufficient stock")
	}
	
	// Check if item already exists
	existingItem := s.itemRepo.GetItemByCartAndProduct(cartID, productID)
	
	if existingItem != nil {
		// Update quantity
		newQuantity := existingItem.Quantity + quantity
		if product.Stock < newQuantity {
			return errors.New("insufficient stock")
		}
		
		existingItem.Quantity = newQuantity
		existingItem.Price = product.Price // Update price
		existingItem.Subtotal = product.Price * float64(newQuantity)
		
		if err := s.itemRepo.UpdateItem(existingItem); err != nil {
			return err
		}
	} else {
		// Create new item
		item := &CartItem{
			ID:        generateID(),
			CartID:    cartID,
			ProductID: productID,
			Quantity:  quantity,
			Price:     product.Price,
			Subtotal:  product.Price * float64(quantity),
		}
		
		if err := s.itemRepo.CreateItem(item); err != nil {
			return err
		}
	}
	
	// Recalculate cart total
	return s.recalculateCart(cartID)
}

// RemoveItem removes item from cart
func (s *CartService) RemoveItem(cartID, itemID string) error {
	lock := s.getCartLock(cartID)
	lock.Lock()
	defer lock.Unlock()
	
	if err := s.itemRepo.DeleteItem(itemID); err != nil {
		return err
	}
	
	return s.recalculateCart(cartID)
}

// UpdateQuantity updates item quantity
func (s *CartService) UpdateQuantity(cartID, itemID string, quantity int) error {
	if quantity <= 0 {
		return s.RemoveItem(cartID, itemID)
	}
	
	lock := s.getCartLock(cartID)
	lock.Lock()
	defer lock.Unlock()
	
	item, err := s.itemRepo.GetItemByID(itemID)
	if err != nil {
		return err
	}
	
	// Check stock
	product, err := s.productRepo.GetProductByID(item.ProductID)
	if err != nil {
		return err
	}
	
	if product.Stock < quantity {
		return errors.New("insufficient stock")
	}
	
	item.Quantity = quantity
	item.Price = product.Price // Update price
	item.Subtotal = product.Price * float64(quantity)
	
	if err := s.itemRepo.UpdateItem(item); err != nil {
		return err
	}
	
	return s.recalculateCart(cartID)
}

// ApplyCoupon applies coupon to cart
func (s *CartService) ApplyCoupon(cartID, couponCode string) error {
	lock := s.getCartLock(cartID)
	lock.Lock()
	defer lock.Unlock()
	
	cart, err := s.cartRepo.GetCartByID(cartID)
	if err != nil {
		return err
	}
	
	// Get coupon
	coupon, err := s.couponRepo.GetCouponByCode(couponCode)
	if err != nil {
		return errors.New("invalid coupon code")
	}
	
	// Validate coupon
	if !coupon.IsActive {
		return errors.New("coupon is not active")
	}
	
	if time.Now().After(coupon.ExpiresAt) {
		return errors.New("coupon has expired")
	}
	
	// Check minimum purchase
	if cart.Subtotal < coupon.MinPurchase {
		return fmt.Errorf("minimum purchase of %.2f required", coupon.MinPurchase)
	}
	
	// Calculate discount
	discount := s.calculateDiscount(cart.Subtotal, coupon)
	
	cart.CouponCode = couponCode
	cart.Discount = discount
	
	if err := s.cartRepo.UpdateCart(cart); err != nil {
		return err
	}
	
	return s.recalculateCart(cartID)
}

// calculateDiscount calculates discount based on coupon type
func (s *CartService) calculateDiscount(subtotal float64, coupon *Coupon) float64 {
	switch coupon.DiscountType {
	case PERCENTAGE:
		return subtotal * (coupon.DiscountValue / 100.0)
	case FIXED_AMOUNT:
		if coupon.DiscountValue > subtotal {
			return subtotal
		}
		return coupon.DiscountValue
	default:
		return 0
	}
}

// recalculateCart recalculates cart totals
func (s *CartService) recalculateCart(cartID string) error {
	cart, err := s.cartRepo.GetCartByID(cartID)
	if err != nil {
		return err
	}
	
	items := s.itemRepo.GetItemsByCart(cartID)
	
	// Calculate subtotal
	subtotal := 0.0
	for _, item := range items {
		subtotal += item.Subtotal
	}
	
	cart.Subtotal = subtotal
	
	// Recalculate discount if coupon exists
	if cart.CouponCode != "" {
		coupon, _ := s.couponRepo.GetCouponByCode(cart.CouponCode)
		if coupon != nil {
			cart.Discount = s.calculateDiscount(subtotal, coupon)
		}
	}
	
	// Calculate total
	cart.Total = subtotal - cart.Discount
	if cart.Total < 0 {
		cart.Total = 0
	}
	
	cart.UpdatedAt = time.Now()
	
	return s.cartRepo.UpdateCart(cart)
}

// GetCart returns cart with items
func (s *CartService) GetCart(cartID string) (*Cart, []*CartItem, error) {
	cart, err := s.cartRepo.GetCartByID(cartID)
	if err != nil {
		return nil, nil, err
	}
	
	items := s.itemRepo.GetItemsByCart(cartID)
	
	return cart, items, nil
}

// Checkout checks out the cart
func (s *CartService) Checkout(cartID string) error {
	lock := s.getCartLock(cartID)
	lock.Lock()
	defer lock.Unlock()
	
	cart, err := s.cartRepo.GetCartByID(cartID)
	if err != nil {
		return err
	}
	
	if cart.Status != ACTIVE {
		return errors.New("cart is not active")
	}
	
	items := s.itemRepo.GetItemsByCart(cartID)
	if len(items) == 0 {
		return errors.New("cart is empty")
	}
	
	// Validate stock for all items
	for _, item := range items {
		product, err := s.productRepo.GetProductByID(item.ProductID)
		if err != nil {
			return err
		}
		
		if product.Stock < item.Quantity {
			return fmt.Errorf("insufficient stock for product %s", product.Name)
		}
	}
	
	// Update cart status
	cart.Status = CHECKED_OUT
	return s.cartRepo.UpdateCart(cart)
}

// SaveCart saves cart for later
func (s *CartService) SaveCart(cartID string) error {
	cart, err := s.cartRepo.GetCartByID(cartID)
	if err != nil {
		return err
	}
	
	cart.Status = SAVED
	return s.cartRepo.UpdateCart(cart)
}

func generateID() string {
	return fmt.Sprintf("ID-%d", time.Now().UnixNano())
}

// Repository interfaces
type CartRepository interface {
	CreateCart(cart *Cart) error
	GetCartByID(id string) (*Cart, error)
	GetActiveCartByUser(userID string) *Cart
	UpdateCart(cart *Cart) error
}

type CartItemRepository interface {
	CreateItem(item *CartItem) error
	GetItemByID(id string) (*CartItem, error)
	GetItemByCartAndProduct(cartID, productID string) *CartItem
	GetItemsByCart(cartID string) []*CartItem
	UpdateItem(item *CartItem) error
	DeleteItem(itemID string) error
}

type ProductRepository interface {
	GetProductByID(id string) (*Product, error)
	UpdateStock(productID string, quantity int) error
}

type CouponRepository interface {
	GetCouponByCode(code string) (*Coupon, error)
}
```

---

## 🎯 Interview Presentation Tips

1. **Concurrency**: "I use per-cart locks to prevent race conditions"
2. **Price Updates**: "I update item prices when quantity changes"
3. **Stock Validation**: "I check stock at add/update and checkout"
4. **Coupon Logic**: "I support both percentage and fixed amount discounts"

---

## 💡 Key Design Decisions

- **Per-Cart Locking**: Prevent concurrent modifications
- **Price Snapshot**: Update prices when items are modified
- **Stock Validation**: Check at multiple stages
- **Cart Expiry**: Automatic expiry after 7 days
