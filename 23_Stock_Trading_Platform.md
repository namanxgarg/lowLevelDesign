# 📈 Stock Trading Platform - LLD Interview Solution

## 📋 Problem Statement

Design a stock trading platform where users can:
- Place buy/sell orders
- View portfolio
- Track order status
- View market data
- Set limit orders

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification

**Questions:**
1. Order types? (Market, Limit, Stop-loss)
2. Order matching algorithm?
3. Real-time prices?
4. Portfolio valuation?
5. Order execution guarantees?

**Functional Requirements:**
- Place order (buy/sell)
- View portfolio
- Get order status
- Cancel order
- View market data

**Non-Functional:**
- Low latency order execution
- Real-time price updates
- Order matching

---

### Step 2: Entity Design

**Entities:**

1. **Order**
   - ID, UserID, StockSymbol, Type, Side, Quantity, Price, Status, CreatedAt

2. **Portfolio**
   - ID, UserID, StockSymbol, Quantity, AveragePrice

3. **Trade**
   - ID, BuyOrderID, SellOrderID, Quantity, Price, ExecutedAt

**Enums:**
- OrderType: MARKET, LIMIT, STOP_LOSS
- OrderSide: BUY, SELL
- OrderStatus: PENDING, PARTIALLY_FILLED, FILLED, CANCELLED

---

### Step 3: Service & Pattern Design

**Main Service: TradingService**

**Key Methods:**
- `PlaceOrder(userID, symbol, side, type, quantity, price)` - Place order
- `CancelOrder(orderID)` - Cancel order
- `GetPortfolio(userID)` - Get portfolio
- `GetOrderStatus(orderID)` - Get status
- `MatchOrders()` - Match orders

---

### Step 4: Code Implementation

```go
package main

import (
	"errors"
	"fmt"
	"sort"
	"sync"
	"time"
)

type OrderType string

const (
	MARKET    OrderType = "MARKET"
	LIMIT     OrderType = "LIMIT"
	STOP_LOSS OrderType = "STOP_LOSS"
)

type OrderSide string

const (
	BUY  OrderSide = "BUY"
	SELL OrderSide = "SELL"
)

type OrderStatus string

const (
	PENDING          OrderStatus = "PENDING"
	PARTIALLY_FILLED OrderStatus = "PARTIALLY_FILLED"
	FILLED           OrderStatus = "FILLED"
	CANCELLED        OrderStatus = "CANCELLED"
)

type Order struct {
	ID         string
	UserID     string
	StockSymbol string
	Type       OrderType
	Side       OrderSide
	Quantity   int
	Price      float64
	Status     OrderStatus
	FilledQuantity int
	CreatedAt  time.Time
}

type Portfolio struct {
	ID           string
	UserID       string
	StockSymbol  string
	Quantity     int
	AveragePrice float64
}

type Trade struct {
	ID          string
	BuyOrderID  string
	SellOrderID string
	Quantity    int
	Price       float64
	ExecutedAt  time.Time
}

type TradingService struct {
	orderRepo    OrderRepository
	portfolioRepo PortfolioRepository
	tradeRepo    TradeRepository
	
	// Order books: symbol -> buy/sell orders
	buyOrders   map[string][]*Order
	sellOrders  map[string][]*Order
	ordersMutex sync.RWMutex
}

func NewTradingService(
	orderRepo OrderRepository,
	portfolioRepo PortfolioRepository,
	tradeRepo TradeRepository,
) *TradingService {
	return &TradingService{
		orderRepo:    orderRepo,
		portfolioRepo: portfolioRepo,
		tradeRepo:    tradeRepo,
		buyOrders:    make(map[string][]*Order),
		sellOrders:   make(map[string][]*Order),
	}
}

// PlaceOrder places a trading order
func (s *TradingService) PlaceOrder(
	userID, symbol string,
	side OrderSide,
	orderType OrderType,
	quantity int,
	price float64,
) (*Order, error) {
	if quantity <= 0 {
		return nil, errors.New("quantity must be positive")
	}
	
	if orderType == LIMIT && price <= 0 {
		return nil, errors.New("limit price required for limit order")
	}
	
	order := &Order{
		ID:            generateID(),
		UserID:        userID,
		StockSymbol:   symbol,
		Type:          orderType,
		Side:          side,
		Quantity:      quantity,
		Price:         price,
		Status:        PENDING,
		FilledQuantity: 0,
		CreatedAt:     time.Now(),
	}
	
	if err := s.orderRepo.Create(order); err != nil {
		return nil, err
	}
	
	// Add to order book
	s.addToOrderBook(order)
	
	// Try to match immediately
	s.matchOrders(symbol)
	
	return order, nil
}

// addToOrderBook adds order to appropriate order book
func (s *TradingService) addToOrderBook(order *Order) {
	s.ordersMutex.Lock()
	defer s.ordersMutex.Unlock()
	
	if order.Side == BUY {
		s.buyOrders[order.StockSymbol] = append(s.buyOrders[order.StockSymbol], order)
		// Sort by price (highest first) for buy orders
		sort.Slice(s.buyOrders[order.StockSymbol], func(i, j int) bool {
			return s.buyOrders[order.StockSymbol][i].Price > s.buyOrders[order.StockSymbol][j].Price
		})
	} else {
		s.sellOrders[order.StockSymbol] = append(s.sellOrders[order.StockSymbol], order)
		// Sort by price (lowest first) for sell orders
		sort.Slice(s.sellOrders[order.StockSymbol], func(i, j int) bool {
			return s.sellOrders[order.StockSymbol][i].Price < s.sellOrders[order.StockSymbol][j].Price
		})
	}
}

// matchOrders matches buy and sell orders
func (s *TradingService) matchOrders(symbol string) {
	s.ordersMutex.Lock()
	defer s.ordersMutex.Unlock()
	
	buyOrders := s.buyOrders[symbol]
	sellOrders := s.sellOrders[symbol]
	
	if len(buyOrders) == 0 || len(sellOrders) == 0 {
		return
	}
	
	// Match orders
	for i := 0; i < len(buyOrders) && i < len(sellOrders); i++ {
		buyOrder := buyOrders[i]
		sellOrder := sellOrders[i]
		
		// Check if prices match
		if buyOrder.Price >= sellOrder.Price {
			// Execute trade
			quantity := min(buyOrder.Quantity-buyOrder.FilledQuantity, 
				sellOrder.Quantity-sellOrder.FilledQuantity)
			price := sellOrder.Price // Price-time priority
			
			s.executeTrade(buyOrder, sellOrder, quantity, price)
			
			// Remove filled orders
			if buyOrder.FilledQuantity >= buyOrder.Quantity {
				buyOrder.Status = FILLED
				s.removeFromOrderBook(buyOrder)
			}
			if sellOrder.FilledQuantity >= sellOrder.Quantity {
				sellOrder.Status = FILLED
				s.removeFromOrderBook(sellOrder)
			}
		}
	}
}

// executeTrade executes a trade
func (s *TradingService) executeTrade(
	buyOrder, sellOrder *Order,
	quantity int,
	price float64,
) {
	// Create trade record
	trade := &Trade{
		ID:          generateID(),
		BuyOrderID:  buyOrder.ID,
		SellOrderID: sellOrder.ID,
		Quantity:    quantity,
		Price:       price,
		ExecutedAt:  time.Now(),
	}
	
	s.tradeRepo.Create(trade)
	
	// Update orders
	buyOrder.FilledQuantity += quantity
	sellOrder.FilledQuantity += quantity
	
	if buyOrder.FilledQuantity < buyOrder.Quantity {
		buyOrder.Status = PARTIALLY_FILLED
	} else {
		buyOrder.Status = FILLED
	}
	
	if sellOrder.FilledQuantity < sellOrder.Quantity {
		sellOrder.Status = PARTIALLY_FILLED
	} else {
		sellOrder.Status = FILLED
	}
	
	s.orderRepo.Update(buyOrder)
	s.orderRepo.Update(sellOrder)
	
	// Update portfolios
	s.updatePortfolio(buyOrder.UserID, buyOrder.StockSymbol, quantity, price, BUY)
	s.updatePortfolio(sellOrder.UserID, sellOrder.StockSymbol, -quantity, price, SELL)
}

// updatePortfolio updates user portfolio
func (s *TradingService) updatePortfolio(
	userID, symbol string,
	quantity int,
	price float64,
	side OrderSide,
) {
	portfolio := s.portfolioRepo.GetByUserAndSymbol(userID, symbol)
	
	if portfolio == nil {
		portfolio = &Portfolio{
			ID:          generateID(),
			UserID:      userID,
			StockSymbol: symbol,
			Quantity:    0,
			AveragePrice: 0,
		}
	}
	
	if side == BUY {
		// Update average price
		totalCost := (portfolio.AveragePrice * float64(portfolio.Quantity)) + (price * float64(quantity))
		portfolio.Quantity += quantity
		portfolio.AveragePrice = totalCost / float64(portfolio.Quantity)
	} else {
		portfolio.Quantity -= quantity
		if portfolio.Quantity == 0 {
			portfolio.AveragePrice = 0
		}
	}
	
	s.portfolioRepo.CreateOrUpdate(portfolio)
}

// removeFromOrderBook removes order from order book
func (s *TradingService) removeFromOrderBook(order *Order) {
	orders := s.buyOrders[order.StockSymbol]
	if order.Side == BUY {
		for i, o := range orders {
			if o.ID == order.ID {
				s.buyOrders[order.StockSymbol] = append(orders[:i], orders[i+1:]...)
				break
			}
		}
	} else {
		orders := s.sellOrders[order.StockSymbol]
		for i, o := range orders {
			if o.ID == order.ID {
				s.sellOrders[order.StockSymbol] = append(orders[:i], orders[i+1:]...)
				break
			}
		}
	}
}

// CancelOrder cancels an order
func (s *TradingService) CancelOrder(orderID string) error {
	order, err := s.orderRepo.GetByID(orderID)
	if err != nil {
		return err
	}
	
	if order.Status == FILLED || order.Status == CANCELLED {
		return errors.New("cannot cancel order")
	}
	
	order.Status = CANCELLED
	if err := s.orderRepo.Update(order); err != nil {
		return err
	}
	
	s.removeFromOrderBook(order)
	return nil
}

// GetPortfolio returns user portfolio
func (s *TradingService) GetPortfolio(userID string) ([]*Portfolio, error) {
	return s.portfolioRepo.GetByUserID(userID), nil
}

func min(a, b int) int {
	if a < b {
		return a
	}
	return b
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

type PortfolioRepository interface {
	CreateOrUpdate(portfolio *Portfolio) error
	GetByUserAndSymbol(userID, symbol string) *Portfolio
	GetByUserID(userID string) []*Portfolio
}

type TradeRepository interface {
	Create(trade *Trade) error
	GetByOrderID(orderID string) []*Trade
}
```

---

## 🎯 Interview Presentation Tips

1. **Order Matching**: "I use price-time priority for matching"
2. **Order Books**: "I maintain separate buy/sell order books per symbol"
3. **Portfolio Tracking**: "I update average price on each trade"
4. **Order Status**: "I track partial fills and full fills"

---

## 💡 Key Design Decisions

- **Order Books**: Maintain sorted order books for matching
- **Price-Time Priority**: Match by price, then time
- **Portfolio Management**: Track average purchase price
- **Partial Fills**: Support partially filled orders
