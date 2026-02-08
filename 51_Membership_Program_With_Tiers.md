# 🎯 Membership Program with Tiers - LLD Interview Solution

## 📋 Problem Statement

Design a backend system for a Membership Program for FirstClub. The platform offers users subscription-based memberships with tiered benefits, integrated with the shopping and checkout journey.

**Key Requirements:**
1. **Membership Plans**: Monthly, Quarterly, and Yearly plans with specific pricing
2. **Membership Benefits**: Free delivery, extra discounts, exclusive deals, early access, priority support (configurable)
3. **User Actions**: Get plans/tiers, subscribe, upgrade/downgrade tier, cancel, track membership
4. **Membership Tiers**: Users progress through tiers (Silver, Gold, Platinum) based on:
   - Number of orders > X
   - Total order value in a month
   - User belonging to a certain cohort

---

## 🧠 Interview Thinking Process

### Step 1: Requirements Clarification (5 minutes)

**My thought process:**
"Let me clarify the requirements to understand the full scope. I need to understand the relationship between plans and tiers, how tier progression works, and how benefits are applied."

**Questions I would ask:**
1. Can a user have multiple active memberships simultaneously?
2. How are tier upgrades/downgrades handled? Immediate or at next billing cycle?
3. What happens to tier when membership expires or is cancelled?
4. Are benefits applied automatically at checkout or manually?
5. Can tier criteria be changed retroactively?
6. What's the relationship between plan (Monthly/Quarterly/Yearly) and tier (Silver/Gold/Platinum)?
7. Can users manually select a tier or is it automatic based on criteria?
8. What happens if a user downgrades - do they lose benefits immediately?
9. How are benefits configured? By admin or hardcoded?
10. What's the scale? (Number of users, orders per day)

**Functional Requirements I identify:**
- Get available membership plans (Monthly, Quarterly, Yearly)
- Get available tiers and their criteria
- Subscribe to a membership plan with tier selection
- Upgrade/downgrade membership tier
- Cancel membership subscription
- Track current membership status and expiry
- Auto-calculate tier based on criteria (orders, order value, cohort)
- Apply membership benefits at checkout
- Configure tier benefits (discounts, delivery, etc.)

**Non-Functional Requirements:**
- Handle concurrent tier calculations
- Fast benefit application at checkout
- Configurable tier criteria and benefits
- Audit trail for tier changes
- Handle tier progression edge cases

---

### Step 2: Entity Design (8 minutes)

**My thought process:**
"I need to separate Membership Plans (billing frequency) from Membership Tiers (benefit levels). A user subscribes to a Plan and has a Tier. The tier can change based on criteria."

**Core Entities:**

1. **MembershipPlan**
   - ID, Name (Monthly/Quarterly/Yearly), Price, Duration (in months), IsActive, CreatedAt

2. **MembershipTier**
   - ID, Name (Silver/Gold/Platinum), Level (1/2/3), IsActive, CreatedAt

3. **TierCriteria** (Criteria for tier progression)
   - ID, TierID, CriteriaType (ORDER_COUNT, ORDER_VALUE, COHORT), Threshold, TimeWindow (for order value), CohortID (if cohort-based), IsActive

4. **TierBenefit** (Configurable benefits per tier)
   - ID, TierID, BenefitType (FREE_DELIVERY, DISCOUNT_PERCENTAGE, EXCLUSIVE_DEALS, EARLY_ACCESS, PRIORITY_SUPPORT), Value (e.g., discount %), CategoryID (optional, for category-specific discounts), IsActive

5. **UserMembership**
   - ID, UserID, PlanID, TierID, Status, StartDate, EndDate, NextBillingDate, AutoRenew, CreatedAt, UpdatedAt

6. **TierHistory** (Audit trail)
   - ID, UserID, OldTierID, NewTierID, Reason (AUTO_UPGRADE, AUTO_DOWNGRADE, MANUAL), CriteriaMet, ChangedAt

7. **UserOrderStats** (Denormalized for fast tier calculation)
   - UserID, OrderCount (last 30 days), TotalOrderValue (last 30 days), LastUpdatedAt

8. **UserCohort** (For cohort-based tier assignment)
   - UserID, CohortID, AssignedAt

9. **Cohort**
   - ID, Name, Description, IsActive

**Enums:**
- MembershipStatus: ACTIVE, CANCELLED, EXPIRED, PAST_DUE
- CriteriaType: ORDER_COUNT, ORDER_VALUE, COHORT
- BenefitType: FREE_DELIVERY, DISCOUNT_PERCENTAGE, EXCLUSIVE_DEALS, EARLY_ACCESS, PRIORITY_SUPPORT
- TierChangeReason: AUTO_UPGRADE, AUTO_DOWNGRADE, MANUAL_UPGRADE, MANUAL_DOWNGRADE

**Key Relationships:**
- UserMembership → MembershipPlan (Many-to-One)
- UserMembership → MembershipTier (Many-to-One)
- MembershipTier → TierCriteria (One-to-Many)
- MembershipTier → TierBenefit (One-to-Many)

---

### Step 3: Service & Pattern Design (10 minutes)

**My thought process:**
"I need multiple services to handle different concerns: membership management, tier calculation, benefit application. I'll use a service-oriented approach with clear separation of concerns."

**Main Services:**

1. **MembershipService** (Core membership operations)
   - `GetAvailablePlans()` - Get all active plans
   - `GetAvailableTiers()` - Get all active tiers with criteria
   - `Subscribe(userID, planID, tierID)` - Subscribe to plan with tier
   - `CancelMembership(userID, membershipID)` - Cancel membership
   - `GetUserMembership(userID)` - Get current membership
   - `RenewMembership(membershipID)` - Auto-renew membership

2. **TierService** (Tier management and calculation)
   - `CalculateTier(userID)` - Calculate tier based on criteria
   - `UpgradeTier(userID, newTierID)` - Manual tier upgrade
   - `DowngradeTier(userID, newTierID)` - Manual tier downgrade
   - `GetTierBenefits(tierID)` - Get benefits for a tier
   - `CheckTierEligibility(userID, tierID)` - Check if user meets tier criteria

3. **BenefitService** (Benefit application)
   - `GetApplicableBenefits(userID, orderItems)` - Get benefits for checkout
   - `ApplyDiscount(userID, orderAmount, categoryID)` - Apply discount
   - `CheckFreeDelivery(userID)` - Check free delivery eligibility
   - `GetExclusiveDeals(userID)` - Get exclusive deals for tier

4. **TierCalculationService** (Background tier recalculation)
   - `RecalculateTierForUser(userID)` - Recalculate tier for user
   - `RecalculateTiersForAllUsers()` - Batch recalculation (background job)
   - `UpdateOrderStats(userID, orderValue)` - Update denormalized stats

**Design Patterns:**
- **Repository Pattern**: Data access abstraction
- **Strategy Pattern**: Different tier calculation strategies (order count, order value, cohort)
- **Observer Pattern**: Notify on tier changes
- **Factory Pattern**: Create tier calculation strategies
- **Service Layer Pattern**: Separation of concerns

**Key Algorithms:**

1. **Tier Calculation Algorithm:**
   ```
   For each tier (ordered by level DESC):
     For each criteria of tier:
       If criteria type is ORDER_COUNT:
         If user order count >= threshold: eligible
       If criteria type is ORDER_VALUE:
         If user order value (in time window) >= threshold: eligible
       If criteria type is COHORT:
         If user belongs to cohort: eligible
     If all criteria met: return tier
   Return lowest tier (default)
   ```

2. **Benefit Application Algorithm:**
   ```
   Get user's current tier
   Get all active benefits for tier
   For each benefit:
     If FREE_DELIVERY: mark order as free delivery
     If DISCOUNT_PERCENTAGE: calculate discount based on category/items
     If EXCLUSIVE_DEALS: add applicable deals to order
   ```

---

## 🔍 Concrete Examples & Flow Scenarios

Let's walk through concrete examples to understand how the system works in different scenarios.

### Example 1: Initial Setup - Database Configuration

**Scenario**: Admin sets up the membership system

**Step 1: Create Membership Plans**
```
Plan 1: Monthly
- ID: "plan_monthly"
- Price: $9.99
- Duration: 1 month

Plan 2: Quarterly  
- ID: "plan_quarterly"
- Price: $24.99 (save $4.98)
- Duration: 3 months

Plan 3: Yearly
- ID: "plan_yearly"
- Price: $89.99 (save $29.89)
- Duration: 12 months
```

**Step 2: Create Membership Tiers**
```
Tier 1: Silver (Level 1)
- ID: "tier_silver"
- Level: 1

Tier 2: Gold (Level 2)
- ID: "tier_gold"
- Level: 2

Tier 3: Platinum (Level 3)
- ID: "tier_platinum"
- Level: 3
```

**Step 3: Configure Tier Criteria**

**Silver Tier Criteria** (Default - no criteria, everyone starts here):
```
No criteria needed - default tier
```

**Gold Tier Criteria**:
```
Criteria 1: ORDER_COUNT
- Threshold: 5 orders
- TimeWindow: 30 days

OR

Criteria 2: ORDER_VALUE
- Threshold: $500
- TimeWindow: 30 days
```

**Platinum Tier Criteria**:
```
Criteria 1: ORDER_COUNT
- Threshold: 15 orders
- TimeWindow: 30 days

AND

Criteria 2: ORDER_VALUE
- Threshold: $1500
- TimeWindow: 30 days

OR

Criteria 3: COHORT
- CohortID: "vip_customers"
```

**Step 4: Configure Tier Benefits**

**Silver Benefits**:
```
Benefit 1: FREE_DELIVERY
- Value: N/A (boolean)

Benefit 2: DISCOUNT_PERCENTAGE
- Value: 5%
- CategoryID: null (applies to all)
```

**Gold Benefits**:
```
Benefit 1: FREE_DELIVERY
- Value: N/A

Benefit 2: DISCOUNT_PERCENTAGE
- Value: 10%
- CategoryID: null

Benefit 3: EXCLUSIVE_DEALS
- Value: N/A
```

**Platinum Benefits**:
```
Benefit 1: FREE_DELIVERY
- Value: N/A

Benefit 2: DISCOUNT_PERCENTAGE
- Value: 15%
- CategoryID: null

Benefit 3: DISCOUNT_PERCENTAGE (Category-specific)
- Value: 20%
- CategoryID: "electronics"

Benefit 4: EXCLUSIVE_DEALS
- Value: N/A

Benefit 5: EARLY_ACCESS
- Value: N/A

Benefit 6: PRIORITY_SUPPORT
- Value: N/A
```

---

### Example 2: New User Subscribes

**Scenario**: User "Alice" (user_id: "user_123") wants to subscribe

**Flow**:

```
1. Alice calls: GET /api/membership/plans
   Response:
   [
     {id: "plan_monthly", name: "Monthly", price: 9.99, duration: 1},
     {id: "plan_quarterly", name: "Quarterly", price: 24.99, duration: 3},
     {id: "plan_yearly", name: "Yearly", price: 89.99, duration: 12}
   ]

2. Alice calls: GET /api/membership/tiers
   Response:
   [
     {
       id: "tier_silver",
       name: "Silver",
       level: 1,
       criteria: []  // No criteria - default
     },
     {
       id: "tier_gold",
       name: "Gold",
       level: 2,
       criteria: [
         {type: "ORDER_COUNT", threshold: 5, timeWindow: 30},
         {type: "ORDER_VALUE", threshold: 500, timeWindow: 30}
       ]
     },
     {
       id: "tier_platinum",
       name: "Platinum",
       level: 3,
       criteria: [
         {type: "ORDER_COUNT", threshold: 15, timeWindow: 30},
         {type: "ORDER_VALUE", threshold: 1500, timeWindow: 30}
       ]
     }
   ]

3. Alice selects: Monthly Plan + Silver Tier
   POST /api/membership/subscribe
   {
     "user_id": "user_123",
     "plan_id": "plan_monthly",
     "tier_id": "tier_silver"
   }

4. System Processing:
   - Validates plan exists and is active ✓
   - Validates tier exists and is active ✓
   - Checks if user already has active membership (no) ✓
   - Creates UserMembership:
     {
       id: "membership_001",
       user_id: "user_123",
       plan_id: "plan_monthly",
       tier_id: "tier_silver",
       status: "ACTIVE",
       start_date: "2024-01-15T10:00:00Z",
       end_date: "2024-02-15T10:00:00Z",
       next_billing_date: "2024-02-15T10:00:00Z",
       auto_renew: true
     }
   - Creates UserOrderStats (initialized to 0):
     {
       user_id: "user_123",
       order_count: 0,
       total_order_value: 0.00,
       last_updated_at: "2024-01-15T10:00:00Z"
     }

5. Response:
   {
     "membership_id": "membership_001",
     "plan": "Monthly",
     "tier": "Silver",
     "status": "ACTIVE",
     "expires_at": "2024-02-15T10:00:00Z",
     "benefits": [
       "Free delivery on eligible orders",
       "5% discount on all items"
     ]
   }
```

---

### Example 3: User Makes Orders - Tier Progression

**Scenario**: Alice makes several orders and progresses through tiers

**Initial State**:
- Membership: Monthly Plan, Silver Tier
- Order Stats: 0 orders, $0 value

**Order 1** (Jan 16, $120):
```
1. Order completes
2. System calls: UpdateOrderStats("user_123", 120.00)
3. UserOrderStats updated:
   {
     user_id: "user_123",
     order_count: 1,
     total_order_value: 120.00,
     last_updated_at: "2024-01-16T14:30:00Z"
   }
4. System calls: RecalculateTierForUser("user_123")
5. Tier Calculation:
   - Check Platinum: 
     * ORDER_COUNT >= 15? No (1 < 15) ✗
   - Check Gold:
     * ORDER_COUNT >= 5? No (1 < 5) ✗
   - Check Silver: Default tier ✓
6. Tier remains: Silver (no change)
```

**Order 2-5** (Jan 17-20, $100 each):
```
After Order 5:
- Order Stats: 5 orders, $520 total value
- Tier Calculation:
  - Check Platinum: ORDER_COUNT >= 15? No ✗
  - Check Gold:
    * ORDER_COUNT >= 5? Yes (5 >= 5) ✓
    * OR ORDER_VALUE >= 500? Yes ($520 >= $500) ✓
  - Gold criteria met! ✓
7. System triggers tier upgrade:
   - Old Tier: Silver
   - New Tier: Gold
   - Reason: AUTO_UPGRADE
8. UserMembership updated:
   - tier_id: "tier_gold"
9. TierHistory created:
   {
     user_id: "user_123",
     old_tier_id: "tier_silver",
     new_tier_id: "tier_gold",
     reason: "AUTO_UPGRADE",
     criteria_met: "ORDER_COUNT: 5, ORDER_VALUE: 520",
     changed_at: "2024-01-20T16:45:00Z"
   }
10. User notified: "Congratulations! You've been upgraded to Gold tier!"
11. Benefits now include:
    - Free delivery
    - 10% discount (up from 5%)
    - Exclusive deals access
```

**Order 6-15** (Jan 21-30, $150 each):
```
After Order 15:
- Order Stats: 15 orders, $2,250 total value
- Tier Calculation:
  - Check Platinum:
    * ORDER_COUNT >= 15? Yes (15 >= 15) ✓
    * AND ORDER_VALUE >= 1500? Yes ($2,250 >= $1,500) ✓
  - Platinum criteria met! ✓
12. System triggers tier upgrade:
    - Old Tier: Gold
    - New Tier: Platinum
    - Reason: AUTO_UPGRADE
13. Benefits now include:
    - Free delivery
    - 15% discount (general)
    - 20% discount on electronics
    - Exclusive deals
    - Early access to sales
    - Priority support
```

---

### Example 4: Benefit Application at Checkout

**Scenario**: Alice (Platinum tier) adds items to cart and checks out

**Cart Contents**:
```
Item 1: Laptop (Electronics category) - $1,000
Item 2: T-shirt (Clothing category) - $30
Item 3: Book (Books category) - $20
Subtotal: $1,050
Delivery Fee: $10
```

**Checkout Flow**:

```
1. User initiates checkout
   POST /api/checkout/calculate
   {
     "user_id": "user_123",
     "items": [
       {id: "item_1", category: "electronics", price: 1000},
       {id: "item_2", category: "clothing", price: 30},
       {id: "item_3", category: "books", price: 20}
     ]
   }

2. System calls: GetApplicableBenefits("user_123")
   - Gets user membership: Platinum tier
   - Gets Platinum benefits:
     * FREE_DELIVERY
     * DISCOUNT_PERCENTAGE: 15% (general)
     * DISCOUNT_PERCENTAGE: 20% (electronics category)
     * EXCLUSIVE_DEALS
     * EARLY_ACCESS
     * PRIORITY_SUPPORT

3. Benefit Application:
   a. Free Delivery:
      - CheckFreeDelivery("user_123") → true
      - Delivery fee: $0 (was $10)
   
   b. Discount Calculation:
      - Electronics item ($1,000):
        * Apply 20% discount (category-specific)
        * Discount: $200
        * Price after discount: $800
      
      - Clothing item ($30):
        * Apply 15% discount (general)
        * Discount: $4.50
        * Price after discount: $25.50
      
      - Books item ($20):
        * Apply 15% discount (general)
        * Discount: $3.00
        * Price after discount: $17.00
   
   c. Total Calculation:
      - Subtotal: $1,050
      - Discount: $207.50 ($200 + $4.50 + $3.00)
      - Delivery: $0 (free)
      - Final Total: $842.50

4. Response:
   {
     "subtotal": 1050.00,
     "discounts": [
       {
         "type": "MEMBERSHIP_DISCOUNT",
         "description": "20% Platinum discount on Electronics",
         "amount": 200.00
       },
       {
         "type": "MEMBERSHIP_DISCOUNT",
         "description": "15% Platinum discount on Clothing",
         "amount": 4.50
       },
       {
         "type": "MEMBERSHIP_DISCOUNT",
         "description": "15% Platinum discount on Books",
         "amount": 3.00
       }
     ],
     "delivery_fee": 0.00,
     "delivery_discount": {
       "type": "FREE_DELIVERY",
       "description": "Free delivery for Platinum members",
       "amount": 10.00
     },
     "total": 842.50,
     "membership_tier": "Platinum",
     "savings": 217.50
   }
```

---

### Example 5: Tier Downgrade Scenario

**Scenario**: Alice's order stats drop below Platinum criteria

**Initial State** (Feb 1):
- Tier: Platinum
- Order Stats: 15 orders, $2,250 (from last 30 days)

**Time Passes** (Feb 15):
- 30-day window shifts
- Old orders (Jan 16-20) fall outside window
- Current stats: 10 orders, $1,500 (from last 30 days)

**Background Job Runs** (Daily tier recalculation):
```
1. System calls: RecalculateTierForUser("user_123")
2. Gets current stats:
   - Order Count: 10
   - Order Value: $1,500
3. Tier Calculation:
   - Check Platinum:
     * ORDER_COUNT >= 15? No (10 < 15) ✗
   - Check Gold:
     * ORDER_COUNT >= 5? Yes (10 >= 5) ✓
     * OR ORDER_VALUE >= 500? Yes ($1,500 >= $500) ✓
   - Gold criteria met ✓
4. Current tier is Platinum, calculated tier is Gold
   - This is a downgrade
5. System triggers tier downgrade:
   - Old Tier: Platinum
   - New Tier: Gold
   - Reason: AUTO_DOWNGRADE
6. UserMembership updated:
   - tier_id: "tier_gold"
7. TierHistory created:
   {
     user_id: "user_123",
     old_tier_id: "tier_platinum",
     new_tier_id: "tier_gold",
     reason: "AUTO_DOWNGRADE",
     criteria_met: "ORDER_COUNT: 10 (below 15), ORDER_VALUE: 1500",
     changed_at: "2024-02-15T03:00:00Z"
   }
8. User notified: "Your tier has been updated to Gold based on recent activity"
9. Benefits reduced:
   - Still have: Free delivery, 10% discount, Exclusive deals
   - Lost: 20% electronics discount, Early access, Priority support
```

**Note**: User still has active membership, just lower tier benefits.

---

### Example 6: Manual Tier Upgrade (Admin Action)

**Scenario**: Admin manually upgrades a VIP customer

**Initial State**:
- User: "user_456"
- Current Tier: Gold
- Order Stats: 8 orders, $600 (doesn't meet Platinum criteria yet)

**Admin Action**:
```
1. Admin calls: POST /api/admin/membership/upgrade-tier
   {
     "user_id": "user_456",
     "new_tier_id": "tier_platinum",
     "reason": "VIP customer - special promotion"
   }

2. System Processing:
   - Validates user has active membership ✓
   - Validates new tier exists ✓
   - Checks new tier level > current tier level ✓
   - Calls: UpgradeTier("user_456", "tier_platinum")

3. Tier Change:
   - Old Tier: Gold
   - New Tier: Platinum
   - Reason: MANUAL_UPGRADE

4. UserMembership updated:
   - tier_id: "tier_platinum"

5. TierHistory created:
   {
     user_id: "user_456",
     old_tier_id: "tier_gold",
     new_tier_id: "tier_platinum",
     reason: "MANUAL_UPGRADE",
     criteria_met: "Admin override - VIP customer",
     changed_at: "2024-02-20T11:00:00Z"
   }

6. User immediately gets Platinum benefits
```

---

### Example 7: Cohort-Based Tier Assignment

**Scenario**: User belongs to a special cohort

**Setup**:
```
Cohort: "beta_testers"
- ID: "cohort_beta"
- Name: "Beta Testers"
- Description: "Early adopters of new features"
```

**Tier Configuration**:
```
Platinum Tier Criteria (Alternative):
- COHORT: "cohort_beta"
```

**User Assignment**:
```
1. Admin assigns user to cohort:
   POST /api/admin/cohorts/assign
   {
     "user_id": "user_789",
     "cohort_id": "cohort_beta"
   }

2. UserCohort created:
   {
     user_id: "user_789",
     cohort_id: "cohort_beta",
     assigned_at: "2024-02-01T10:00:00Z"
   }

3. User subscribes to membership:
   - Plan: Yearly
   - Initial Tier: Silver (default)

4. System recalculates tier:
   - Check Platinum:
     * COHORT = "cohort_beta"? 
     * User belongs to cohort? Yes ✓
   - Platinum criteria met! ✓

5. Auto-upgrade to Platinum:
   - Old Tier: Silver
   - New Tier: Platinum
   - Reason: AUTO_UPGRADE
   - Criteria: COHORT membership
```

---

### Example 8: Multiple Criteria Types (AND Logic)

**Scenario**: Platinum tier requires BOTH order count AND order value

**Tier Configuration**:
```
Platinum Tier Criteria:
1. ORDER_COUNT >= 15 (AND)
2. ORDER_VALUE >= 1500 (AND)
```

**User States**:

**State A**: 20 orders, $800 total
```
Tier Calculation:
- Check Platinum:
  * ORDER_COUNT >= 15? Yes (20 >= 15) ✓
  * AND ORDER_VALUE >= 1500? No ($800 < $1,500) ✗
- Result: Gold (doesn't meet both criteria)
```

**State B**: 10 orders, $2,000 total
```
Tier Calculation:
- Check Platinum:
  * ORDER_COUNT >= 15? No (10 < 15) ✗
  * AND ORDER_VALUE >= 1500? Yes ($2,000 >= $1,500) ✓
- Result: Gold (doesn't meet both criteria)
```

**State C**: 18 orders, $1,800 total
```
Tier Calculation:
- Check Platinum:
  * ORDER_COUNT >= 15? Yes (18 >= 15) ✓
  * AND ORDER_VALUE >= 1500? Yes ($1,800 >= $1,500) ✓
- Result: Platinum (meets both criteria) ✓
```

---

### Example 9: Membership Renewal with Tier Recalculation

**Scenario**: Alice's monthly membership renews

**Before Renewal** (Feb 14):
- Membership expires: Feb 15
- Current Tier: Gold
- Order Stats: 12 orders, $1,200

**Renewal Process** (Feb 15, 10:00 AM):
```
1. Background job: ProcessRenewals()
2. Finds membership expiring today: "membership_001"
3. Calls: RenewMembership("membership_001")

4. Renewal Steps:
   a. Check auto_renew: true ✓
   b. Get plan: Monthly (1 month duration)
   c. Extend dates:
      - Old end_date: Feb 15
      - New end_date: Mar 15
      - New next_billing_date: Mar 15
   
   d. Recalculate tier before renewal:
      - Current stats: 12 orders, $1,200
      - Check Platinum:
        * ORDER_COUNT >= 15? No (12 < 15) ✗
      - Check Gold:
        * ORDER_COUNT >= 5? Yes (12 >= 5) ✓
      - Tier remains: Gold
   
   e. Update membership:
      {
        end_date: "2024-03-15T10:00:00Z",
        next_billing_date: "2024-03-15T10:00:00Z",
        updated_at: "2024-02-15T10:00:00Z"
      }

5. Process payment (separate service)
6. If payment succeeds:
   - Membership continues with Gold tier
7. If payment fails:
   - Status changes to PAST_DUE
   - Benefits suspended until payment
```

---

### Example 10: Edge Cases

**Edge Case 1: User with No Orders**
```
User: "user_new"
Membership: Monthly, Silver
Order Stats: 0 orders, $0

Tier Calculation:
- Platinum: No ✗
- Gold: No ✗
- Silver: Default ✓

Result: Silver (correct - default tier)
```

**Edge Case 2: Concurrent Order Updates**
```
Scenario: Two orders complete simultaneously for same user

Order A completes → Updates stats: 4 orders, $400
Order B completes → Updates stats: 5 orders, $500

With Mutex Lock:
1. Order A acquires lock
2. Order A reads: 3 orders, $300
3. Order A updates: 4 orders, $400
4. Order A releases lock
5. Order B acquires lock
6. Order B reads: 4 orders, $400
7. Order B updates: 5 orders, $500
8. Order B releases lock
9. Tier recalculation: Gold tier achieved ✓

Without Lock (Race Condition):
- Both read: 3 orders
- Both update: 4 orders (lost update!)
- Final: 4 orders (should be 5) ✗
```

**Edge Case 3: Expired Membership**
```
User: "user_expired"
Membership Status: EXPIRED
Tier: Was Platinum

Checkout Attempt:
1. GetApplicableBenefits("user_expired")
2. Gets membership: Status = EXPIRED
3. Returns: [] (no benefits)
4. User sees regular pricing (no discounts)
```

**Edge Case 4: Category-Specific Discount Overlap**
```
User: Platinum tier
Cart:
- Electronics item: $100
- General item: $50

Benefits:
- 15% general discount
- 20% electronics discount

Application:
- Electronics: 20% discount (higher, category-specific wins)
- General: 15% discount
- Total discount: $27.50 (not 20% of everything)
```

---

## 🎯 Key Insights from Examples

1. **Tier Calculation is Greedy**: System checks highest tier first, works down
2. **Criteria Logic**: Can be AND (all must meet) or OR (any can meet)
3. **Benefits Stack**: Multiple benefits apply simultaneously
4. **Immediate Effect**: Tier changes apply immediately to next checkout
5. **Stats Window**: 30-day rolling window for order-based criteria
6. **Concurrency**: Mutex ensures stats updates are atomic
7. **Flexibility**: Manual overrides possible for special cases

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

// ==================== Enums ====================

type MembershipStatus string

const (
	ACTIVE   MembershipStatus = "ACTIVE"
	CANCELLED MembershipStatus = "CANCELLED"
	EXPIRED  MembershipStatus = "EXPIRED"
	PAST_DUE MembershipStatus = "PAST_DUE"
)

type CriteriaType string

const (
	ORDER_COUNT  CriteriaType = "ORDER_COUNT"
	ORDER_VALUE  CriteriaType = "ORDER_VALUE"
	COHORT       CriteriaType = "COHORT"
)

type BenefitType string

const (
	FREE_DELIVERY        BenefitType = "FREE_DELIVERY"
	DISCOUNT_PERCENTAGE  BenefitType = "DISCOUNT_PERCENTAGE"
	EXCLUSIVE_DEALS      BenefitType = "EXCLUSIVE_DEALS"
	EARLY_ACCESS         BenefitType = "EARLY_ACCESS"
	PRIORITY_SUPPORT     BenefitType = "PRIORITY_SUPPORT"
)

type TierChangeReason string

const (
	AUTO_UPGRADE      TierChangeReason = "AUTO_UPGRADE"
	AUTO_DOWNGRADE    TierChangeReason = "AUTO_DOWNGRADE"
	MANUAL_UPGRADE    TierChangeReason = "MANUAL_UPGRADE"
	MANUAL_DOWNGRADE  TierChangeReason = "MANUAL_DOWNGRADE"
)

// ==================== Entities ====================

type MembershipPlan struct {
	ID        string
	Name      string // "Monthly", "Quarterly", "Yearly"
	Price     float64
	Duration  int    // months
	IsActive  bool
	CreatedAt time.Time
}

type MembershipTier struct {
	ID        string
	Name      string // "Silver", "Gold", "Platinum"
	Level     int    // 1, 2, 3 (higher = better)
	IsActive  bool
	CreatedAt time.Time
}

type TierCriteria struct {
	ID          string
	TierID      string
	CriteriaType CriteriaType
	Threshold   float64 // For ORDER_COUNT and ORDER_VALUE
	TimeWindow  int     // days (for ORDER_VALUE)
	CohortID    *string // For COHORT type
	IsActive    bool
}

type TierBenefit struct {
	ID         string
	TierID     string
	BenefitType BenefitType
	Value      float64 // e.g., discount percentage
	CategoryID *string // Optional, for category-specific discounts
	IsActive   bool
}

type UserMembership struct {
	ID             string
	UserID         string
	PlanID         string
	TierID         string
	Status         MembershipStatus
	StartDate      time.Time
	EndDate        time.Time
	NextBillingDate time.Time
	AutoRenew      bool
	CreatedAt      time.Time
	UpdatedAt      time.Time
}

type TierHistory struct {
	ID         string
	UserID     string
	OldTierID  *string
	NewTierID  string
	Reason     TierChangeReason
	CriteriaMet string // JSON or description
	ChangedAt  time.Time
}

type UserOrderStats struct {
	UserID          string
	OrderCount      int       // Last 30 days
	TotalOrderValue float64   // Last 30 days
	LastUpdatedAt   time.Time
}

type UserCohort struct {
	UserID     string
	CohortID   string
	AssignedAt time.Time
}

// ==================== Repositories ====================

type MembershipPlanRepository interface {
	GetAllActive() ([]*MembershipPlan, error)
	GetByID(id string) (*MembershipPlan, error)
}

type MembershipTierRepository interface {
	GetAllActive() ([]*MembershipTier, error)
	GetByID(id string) (*MembershipTier, error)
	GetByLevel(level int) (*MembershipTier, error)
}

type TierCriteriaRepository interface {
	GetByTierID(tierID string) ([]*TierCriteria, error)
	GetAllActive() ([]*TierCriteria, error)
}

type TierBenefitRepository interface {
	GetByTierID(tierID string) ([]*TierBenefit, error)
}

type UserMembershipRepository interface {
	GetByUserID(userID string) (*UserMembership, error)
	Create(membership *UserMembership) error
	Update(membership *UserMembership) error
	GetByID(id string) (*UserMembership, error)
}

type TierHistoryRepository interface {
	Create(history *TierHistory) error
	GetByUserID(userID string) ([]*TierHistory, error)
}

type UserOrderStatsRepository interface {
	GetByUserID(userID string) (*UserOrderStats, error)
	Update(stats *UserOrderStats) error
	IncrementOrderCount(userID string, orderValue float64) error
}

type UserCohortRepository interface {
	GetByUserID(userID string) (*UserCohort, error)
}

// ==================== Strategy Pattern for Tier Calculation ====================

type TierCalculationStrategy interface {
	IsEligible(userID string, criteria *TierCriteria) (bool, error)
}

type OrderCountStrategy struct {
	orderStatsRepo UserOrderStatsRepository
}

func (s *OrderCountStrategy) IsEligible(userID string, criteria *TierCriteria) (bool, error) {
	stats, err := s.orderStatsRepo.GetByUserID(userID)
	if err != nil {
		return false, err
	}
	return stats.OrderCount >= int(criteria.Threshold), nil
}

type OrderValueStrategy struct {
	orderStatsRepo UserOrderStatsRepository
}

func (s *OrderValueStrategy) IsEligible(userID string, criteria *TierCriteria) (bool, error) {
	stats, err := s.orderStatsRepo.GetByUserID(userID)
	if err != nil {
		return false, err
	}
	return stats.TotalOrderValue >= criteria.Threshold, nil
}

type CohortStrategy struct {
	cohortRepo UserCohortRepository
}

func (s *CohortStrategy) IsEligible(userID string, criteria *TierCriteria) (bool, error) {
	if criteria.CohortID == nil {
		return false, errors.New("cohort ID required for cohort criteria")
	}
	userCohort, err := s.cohortRepo.GetByUserID(userID)
	if err != nil {
		return false, err
	}
	return userCohort != nil && userCohort.CohortID == *criteria.CohortID, nil
}

type TierCalculationStrategyFactory struct {
	orderStatsRepo UserOrderStatsRepository
	cohortRepo     UserCohortRepository
}

func (f *TierCalculationStrategyFactory) GetStrategy(criteriaType CriteriaType) TierCalculationStrategy {
	switch criteriaType {
	case ORDER_COUNT:
		return &OrderCountStrategy{orderStatsRepo: f.orderStatsRepo}
	case ORDER_VALUE:
		return &OrderValueStrategy{orderStatsRepo: f.orderStatsRepo}
	case COHORT:
		return &CohortStrategy{cohortRepo: f.cohortRepo}
	default:
		return nil
	}
}

// ==================== Services ====================

type MembershipService struct {
	planRepo     MembershipPlanRepository
	tierRepo     MembershipTierRepository
	membershipRepo UserMembershipRepository
	tierService  *TierService
	mu           sync.RWMutex
}

func NewMembershipService(
	planRepo MembershipPlanRepository,
	tierRepo MembershipTierRepository,
	membershipRepo UserMembershipRepository,
	tierService *TierService,
) *MembershipService {
	return &MembershipService{
		planRepo:      planRepo,
		tierRepo:      tierRepo,
		membershipRepo: membershipRepo,
		tierService:   tierService,
	}
}

func (s *MembershipService) GetAvailablePlans() ([]*MembershipPlan, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	return s.planRepo.GetAllActive()
}

func (s *MembershipService) GetAvailableTiers() ([]*MembershipTier, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	return s.tierRepo.GetAllActive()
}

func (s *MembershipService) Subscribe(userID, planID, tierID string) (*UserMembership, error) {
	s.mu.Lock()
	defer s.mu.Unlock()

	// Check if user already has active membership
	existing, _ := s.membershipRepo.GetByUserID(userID)
	if existing != nil && existing.Status == ACTIVE {
		return nil, errors.New("user already has active membership")
	}

	// Validate plan
	plan, err := s.planRepo.GetByID(planID)
	if err != nil || !plan.IsActive {
		return nil, errors.New("invalid or inactive plan")
	}

	// Validate tier
	tier, err := s.tierRepo.GetByID(tierID)
	if err != nil || !tier.IsActive {
		return nil, errors.New("invalid or inactive tier")
	}

	// Check tier eligibility (optional - can allow manual selection)
	eligible, _ := s.tierService.CheckTierEligibility(userID, tierID)
	if !eligible {
		// Could still allow but log warning
		fmt.Printf("Warning: User %s subscribing to tier %s without meeting criteria\n", userID, tierID)
	}

	now := time.Now()
	membership := &UserMembership{
		ID:             generateID(),
		UserID:         userID,
		PlanID:         planID,
		TierID:         tierID,
		Status:         ACTIVE,
		StartDate:      now,
		EndDate:        now.AddDate(0, plan.Duration, 0),
		NextBillingDate: now.AddDate(0, plan.Duration, 0),
		AutoRenew:      true,
		CreatedAt:      now,
		UpdatedAt:      now,
	}

	if err := s.membershipRepo.Create(membership); err != nil {
		return nil, err
	}

	return membership, nil
}

func (s *MembershipService) CancelMembership(userID string) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	membership, err := s.membershipRepo.GetByUserID(userID)
	if err != nil {
		return err
	}

	if membership.Status != ACTIVE {
		return errors.New("membership is not active")
	}

	membership.Status = CANCELLED
	membership.AutoRenew = false
	membership.UpdatedAt = time.Now()

	return s.membershipRepo.Update(membership)
}

func (s *MembershipService) GetUserMembership(userID string) (*UserMembership, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	return s.membershipRepo.GetByUserID(userID)
}

func (s *MembershipService) RenewMembership(membershipID string) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	membership, err := s.membershipRepo.GetByID(membershipID)
	if err != nil {
		return err
	}

	if !membership.AutoRenew {
		return errors.New("auto-renew is disabled")
	}

	plan, err := s.planRepo.GetByID(membership.PlanID)
	if err != nil {
		return err
	}

	now := time.Now()
	membership.EndDate = membership.EndDate.AddDate(0, plan.Duration, 0)
	membership.NextBillingDate = membership.EndDate
	membership.UpdatedAt = now

	// Recalculate tier before renewal
	newTierID, err := s.tierService.CalculateTier(membership.UserID)
	if err == nil && newTierID != membership.TierID {
		// Auto-upgrade/downgrade tier
		s.tierService.ChangeTier(membership.UserID, membership.TierID, newTierID, AUTO_UPGRADE)
		membership.TierID = newTierID
	}

	return s.membershipRepo.Update(membership)
}

// ==================== Tier Service ====================

type TierService struct {
	tierRepo         MembershipTierRepository
	criteriaRepo     TierCriteriaRepository
	membershipRepo   UserMembershipRepository
	historyRepo      TierHistoryRepository
	strategyFactory  *TierCalculationStrategyFactory
	mu               sync.RWMutex
}

func NewTierService(
	tierRepo MembershipTierRepository,
	criteriaRepo TierCriteriaRepository,
	membershipRepo UserMembershipRepository,
	historyRepo TierHistoryRepository,
	strategyFactory *TierCalculationStrategyFactory,
) *TierService {
	return &TierService{
		tierRepo:        tierRepo,
		criteriaRepo:    criteriaRepo,
		membershipRepo:  membershipRepo,
		historyRepo:     historyRepo,
		strategyFactory: strategyFactory,
	}
}

func (s *TierService) CalculateTier(userID string) (string, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()

	// Get all tiers ordered by level (highest first)
	tiers, err := s.tierRepo.GetAllActive()
	if err != nil {
		return "", err
	}

	// Sort tiers by level descending (highest tier first)
	// For simplicity, assuming tiers are returned in order
	// In production, sort by Level field

	// Check each tier from highest to lowest
	for i := len(tiers) - 1; i >= 0; i-- {
		tier := tiers[i]
		eligible, err := s.CheckTierEligibility(userID, tier.ID)
		if err != nil {
			continue
		}
		if eligible {
			return tier.ID, nil
		}
	}

	// Return lowest tier as default
	if len(tiers) > 0 {
		return tiers[0].ID, nil
	}

	return "", errors.New("no tiers available")
}

func (s *TierService) CheckTierEligibility(userID, tierID string) (bool, error) {
	criteriaList, err := s.criteriaRepo.GetByTierID(tierID)
	if err != nil {
		return false, err
	}

	if len(criteriaList) == 0 {
		return true, nil // No criteria = eligible
	}

	// All criteria must be met (AND logic)
	for _, criteria := range criteriaList {
		if !criteria.IsActive {
			continue
		}

		strategy := s.strategyFactory.GetStrategy(criteria.CriteriaType)
		if strategy == nil {
			continue
		}

		eligible, err := strategy.IsEligible(userID, criteria)
		if err != nil || !eligible {
			return false, nil
		}
	}

	return true, nil
}

func (s *TierService) UpgradeTier(userID, newTierID string) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	membership, err := s.membershipRepo.GetByUserID(userID)
	if err != nil {
		return err
	}

	if membership.Status != ACTIVE {
		return errors.New("membership is not active")
	}

	oldTierID := membership.TierID
	newTier, err := s.tierRepo.GetByID(newTierID)
	if err != nil {
		return err
	}

	oldTier, _ := s.tierRepo.GetByID(oldTierID)
	if oldTier != nil && newTier.Level <= oldTier.Level {
		return errors.New("new tier must be higher level")
	}

	return s.ChangeTier(userID, oldTierID, newTierID, MANUAL_UPGRADE)
}

func (s *TierService) DowngradeTier(userID, newTierID string) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	membership, err := s.membershipRepo.GetByUserID(userID)
	if err != nil {
		return err
	}

	if membership.Status != ACTIVE {
		return errors.New("membership is not active")
	}

	oldTierID := membership.TierID
	newTier, err := s.tierRepo.GetByID(newTierID)
	if err != nil {
		return err
	}

	oldTier, _ := s.tierRepo.GetByID(oldTierID)
	if oldTier != nil && newTier.Level >= oldTier.Level {
		return errors.New("new tier must be lower level")
	}

	return s.ChangeTier(userID, oldTierID, newTierID, MANUAL_DOWNGRADE)
}

func (s *TierService) ChangeTier(userID, oldTierID, newTierID string, reason TierChangeReason) error {
	membership, err := s.membershipRepo.GetByUserID(userID)
	if err != nil {
		return err
	}

	membership.TierID = newTierID
	membership.UpdatedAt = time.Now()

	if err := s.membershipRepo.Update(membership); err != nil {
		return err
	}

	// Record tier history
	history := &TierHistory{
		ID:         generateID(),
		UserID:     userID,
		OldTierID:  &oldTierID,
		NewTierID:  newTierID,
		Reason:     reason,
		CriteriaMet: "N/A", // Could be enhanced
		ChangedAt:  time.Now(),
	}

	return s.historyRepo.Create(history)
}

func (s *TierService) GetTierBenefits(tierID string) ([]*TierBenefit, error) {
	// This would be called by BenefitService
	return nil, nil // Placeholder
}

// ==================== Benefit Service ====================

type BenefitService struct {
	tierRepo      MembershipTierRepository
	benefitRepo   TierBenefitRepository
	membershipRepo UserMembershipRepository
	mu            sync.RWMutex
}

func NewBenefitService(
	tierRepo MembershipTierRepository,
	benefitRepo TierBenefitRepository,
	membershipRepo UserMembershipRepository,
) *BenefitService {
	return &BenefitService{
		tierRepo:      tierRepo,
		benefitRepo:   benefitRepo,
		membershipRepo: membershipRepo,
	}
}

type ApplicableBenefit struct {
	BenefitType BenefitType
	Value       float64
	CategoryID  *string
	Description string
}

func (s *BenefitService) GetApplicableBenefits(userID string) ([]*ApplicableBenefit, error) {
	s.mu.RLock()
	defer s.mu.RUnlock()

	membership, err := s.membershipRepo.GetByUserID(userID)
	if err != nil {
		return nil, err
	}

	if membership.Status != ACTIVE {
		return []*ApplicableBenefit{}, nil
	}

	benefits, err := s.benefitRepo.GetByTierID(membership.TierID)
	if err != nil {
		return nil, err
	}

	applicable := make([]*ApplicableBenefit, 0)
	for _, benefit := range benefits {
		if !benefit.IsActive {
			continue
		}

		applicable = append(applicable, &ApplicableBenefit{
			BenefitType:  benefit.BenefitType,
			Value:        benefit.Value,
			CategoryID:   benefit.CategoryID,
			Description:  s.getBenefitDescription(benefit),
		})
	}

	return applicable, nil
}

func (s *BenefitService) ApplyDiscount(userID string, orderAmount float64, categoryID *string) (float64, error) {
	benefits, err := s.GetApplicableBenefits(userID)
	if err != nil {
		return 0, err
	}

	discount := 0.0
	for _, benefit := range benefits {
		if benefit.BenefitType == DISCOUNT_PERCENTAGE {
			// If category-specific, check if category matches
			if benefit.CategoryID != nil {
				if categoryID == nil || *benefit.CategoryID != *categoryID {
					continue
				}
			}
			discount += orderAmount * (benefit.Value / 100.0)
		}
	}

	return discount, nil
}

func (s *BenefitService) CheckFreeDelivery(userID string) (bool, error) {
	benefits, err := s.GetApplicableBenefits(userID)
	if err != nil {
		return false, err
	}

	for _, benefit := range benefits {
		if benefit.BenefitType == FREE_DELIVERY {
			return true, nil
		}
	}

	return false, nil
}

func (s *BenefitService) getBenefitDescription(benefit *TierBenefit) string {
	switch benefit.BenefitType {
	case FREE_DELIVERY:
		return "Free delivery on eligible orders"
	case DISCOUNT_PERCENTAGE:
		return fmt.Sprintf("%.0f%% discount", benefit.Value)
	case EXCLUSIVE_DEALS:
		return "Access to exclusive deals"
	case EARLY_ACCESS:
		return "Early access to sales"
	case PRIORITY_SUPPORT:
		return "Priority customer support"
	default:
		return "Membership benefit"
	}
}

// ==================== Tier Calculation Service (Background Jobs) ====================

type TierCalculationService struct {
	tierService      *TierService
	membershipRepo   UserMembershipRepository
	orderStatsRepo   UserOrderStatsRepository
	mu               sync.Mutex
}

func NewTierCalculationService(
	tierService *TierService,
	membershipRepo UserMembershipRepository,
	orderStatsRepo UserOrderStatsRepository,
) *TierCalculationService {
	return &TierCalculationService{
		tierService:    tierService,
		membershipRepo: membershipRepo,
		orderStatsRepo: orderStatsRepo,
	}
}

func (s *TierCalculationService) RecalculateTierForUser(userID string) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	membership, err := s.membershipRepo.GetByUserID(userID)
	if err != nil {
		return err
	}

	if membership.Status != ACTIVE {
		return nil // No need to recalculate for inactive memberships
	}

	newTierID, err := s.tierService.CalculateTier(userID)
	if err != nil {
		return err
	}

	if newTierID != membership.TierID {
		// Determine if upgrade or downgrade
		oldTier, _ := s.tierService.tierRepo.GetByID(membership.TierID)
		newTier, _ := s.tierService.tierRepo.GetByID(newTierID)

		var reason TierChangeReason
		if oldTier != nil && newTier != nil {
			if newTier.Level > oldTier.Level {
				reason = AUTO_UPGRADE
			} else {
				reason = AUTO_DOWNGRADE
			}
		} else {
			reason = AUTO_UPGRADE
		}

		return s.tierService.ChangeTier(userID, membership.TierID, newTierID, reason)
	}

	return nil
}

func (s *TierCalculationService) UpdateOrderStats(userID string, orderValue float64) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	stats, err := s.orderStatsRepo.GetByUserID(userID)
	if err != nil {
		// Create new stats
		stats = &UserOrderStats{
			UserID:          userID,
			OrderCount:      1,
			TotalOrderValue: orderValue,
			LastUpdatedAt:   time.Now(),
		}
		return s.orderStatsRepo.Update(stats)
	}

	// Check if stats are within 30-day window
	thirtyDaysAgo := time.Now().AddDate(0, 0, -30)
	if stats.LastUpdatedAt.Before(thirtyDaysAgo) {
		// Reset stats if older than 30 days
		stats.OrderCount = 1
		stats.TotalOrderValue = orderValue
	} else {
		stats.OrderCount++
		stats.TotalOrderValue += orderValue
	}

	stats.LastUpdatedAt = time.Now()

	if err := s.orderStatsRepo.Update(stats); err != nil {
		return err
	}

	// Trigger tier recalculation
	return s.RecalculateTierForUser(userID)
}

// ==================== Helper Functions ====================

func generateID() string {
	return fmt.Sprintf("id_%d", time.Now().UnixNano())
}

// ==================== Example Usage ====================

func main() {
	// Initialize repositories (would be actual implementations)
	var planRepo MembershipPlanRepository
	var tierRepo MembershipTierRepository
	var membershipRepo UserMembershipRepository
	var criteriaRepo TierCriteriaRepository
	var benefitRepo TierBenefitRepository
	var historyRepo TierHistoryRepository
	var orderStatsRepo UserOrderStatsRepository
	var cohortRepo UserCohortRepository

	// Initialize strategy factory
	strategyFactory := &TierCalculationStrategyFactory{
		orderStatsRepo: orderStatsRepo,
		cohortRepo:     cohortRepo,
	}

	// Initialize services
	tierService := NewTierService(tierRepo, criteriaRepo, membershipRepo, historyRepo, strategyFactory)
	membershipService := NewMembershipService(planRepo, tierRepo, membershipRepo, tierService)
	benefitService := NewBenefitService(tierRepo, benefitRepo, membershipRepo)
	tierCalcService := NewTierCalculationService(tierService, membershipRepo, orderStatsRepo)

	// Example: User subscribes to membership
	userID := "user123"
	planID := "plan_monthly"
	tierID := "tier_silver"

	membership, err := membershipService.Subscribe(userID, planID, tierID)
	if err != nil {
		fmt.Printf("Error subscribing: %v\n", err)
		return
	}

	fmt.Printf("User subscribed: %+v\n", membership)

	// Example: Get user's benefits
	benefits, err := benefitService.GetApplicableBenefits(userID)
	if err != nil {
		fmt.Printf("Error getting benefits: %v\n", err)
		return
	}

	fmt.Printf("Applicable benefits: %+v\n", benefits)

	// Example: Update order stats (called after order completion)
	err = tierCalcService.UpdateOrderStats(userID, 150.0)
	if err != nil {
		fmt.Printf("Error updating stats: %v\n", err)
		return
	}

	// Example: Check free delivery
	hasFreeDelivery, _ := benefitService.CheckFreeDelivery(userID)
	fmt.Printf("Has free delivery: %v\n", hasFreeDelivery)
}
```

---

## 🎯 Key Design Decisions

### 1. **Separation of Plans and Tiers**
- **Decision**: Plans (Monthly/Quarterly/Yearly) are separate from Tiers (Silver/Gold/Platinum)
- **Rationale**: Allows flexibility - a user can be on Monthly plan but Gold tier, or Yearly plan but Silver tier
- **Tradeoff**: More complex but more flexible than coupling plan and tier

### 2. **Configurable Tier Criteria**
- **Decision**: Tier criteria stored in database, not hardcoded
- **Rationale**: Business can change criteria without code deployment
- **Tradeoff**: More complex queries but more maintainable

### 3. **Denormalized Order Stats**
- **Decision**: Store `UserOrderStats` table for fast tier calculation
- **Rationale**: Avoids expensive aggregations on every tier check
- **Tradeoff**: Need to keep stats in sync, but much faster queries

### 4. **Strategy Pattern for Criteria**
- **Decision**: Different strategies for ORDER_COUNT, ORDER_VALUE, COHORT
- **Rationale**: Easy to add new criteria types without modifying existing code
- **Tradeoff**: More classes but better extensibility

### 5. **Tier History Audit Trail**
- **Decision**: Store all tier changes in `TierHistory`
- **Rationale**: Important for debugging, compliance, and user transparency
- **Tradeoff**: Additional storage but valuable for operations

### 6. **Auto vs Manual Tier Changes**
- **Decision**: Support both automatic (based on criteria) and manual tier changes
- **Rationale**: Business may want to manually upgrade VIP users
- **Tradeoff**: More complex state management but more flexible

---

## 🔄 Important Flows

### Flow 1: User Subscribes to Membership
```
1. User calls GetAvailablePlans() → Returns Monthly/Quarterly/Yearly plans
2. User calls GetAvailableTiers() → Returns Silver/Gold/Platinum tiers
3. User selects plan + tier
4. System validates plan and tier are active
5. System optionally checks tier eligibility (can allow manual selection)
6. System creates UserMembership with ACTIVE status
7. System sets EndDate = StartDate + Plan Duration
8. System sets NextBillingDate = EndDate
```

### Flow 2: Tier Auto-Upgrade
```
1. User completes order
2. Order service calls UpdateOrderStats(userID, orderValue)
3. TierCalculationService updates UserOrderStats
4. TierCalculationService calls RecalculateTierForUser()
5. TierService.CalculateTier() checks all tiers from highest to lowest
6. For each tier, checks all criteria using Strategy pattern
7. If new tier found, calls ChangeTier() with AUTO_UPGRADE reason
8. Updates UserMembership.TierID
9. Creates TierHistory record
10. Notifies user (via observer pattern - not shown)
```

### Flow 3: Apply Benefits at Checkout
```
1. User initiates checkout
2. Checkout service calls GetApplicableBenefits(userID)
3. BenefitService gets user's active membership
4. BenefitService gets all benefits for user's tier
5. For each order item:
   - Check if FREE_DELIVERY applies → mark delivery as free
   - Check if DISCOUNT_PERCENTAGE applies → calculate discount
   - Check if EXCLUSIVE_DEALS applies → add deals
6. Apply discounts to order total
7. Return final order with benefits applied
```

### Flow 4: Manual Tier Upgrade/Downgrade
```
1. Admin/User requests tier change
2. System validates new tier is higher/lower than current
3. System calls ChangeTier() with MANUAL_UPGRADE/DOWNGRADE reason
4. Updates UserMembership.TierID
5. Creates TierHistory record
6. Benefits apply immediately (next checkout)
```

---

## 🚀 Scalability Considerations

### 1. **Tier Recalculation**
- **Problem**: Recalculating tiers for all users is expensive
- **Solution**: 
  - Background job runs daily/weekly
  - Only recalculate for users with recent orders
  - Use queue for async processing

### 2. **Order Stats Updates**
- **Problem**: High write volume on UserOrderStats
- **Solution**:
  - Batch updates
  - Use eventual consistency
  - Cache recent stats

### 3. **Benefit Lookups**
- **Problem**: Frequent benefit lookups at checkout
- **Solution**:
  - Cache tier benefits in Redis
  - Cache user's current tier
  - Invalidate cache on tier change

### 4. **Concurrent Tier Changes**
- **Problem**: Multiple orders updating tier simultaneously
- **Solution**:
  - Use mutex/locks (as shown in code)
  - Use database transactions
  - Idempotent tier change operations

---

## 📊 Database Schema (SQL-like)

```sql
-- Membership Plans
CREATE TABLE membership_plans (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    duration_months INT NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Membership Tiers
CREATE TABLE membership_tiers (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    level INT NOT NULL UNIQUE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tier Criteria
CREATE TABLE tier_criteria (
    id VARCHAR(50) PRIMARY KEY,
    tier_id VARCHAR(50) NOT NULL,
    criteria_type ENUM('ORDER_COUNT', 'ORDER_VALUE', 'COHORT') NOT NULL,
    threshold DECIMAL(10,2),
    time_window_days INT,
    cohort_id VARCHAR(50),
    is_active BOOLEAN DEFAULT true,
    FOREIGN KEY (tier_id) REFERENCES membership_tiers(id)
);

-- Tier Benefits
CREATE TABLE tier_benefits (
    id VARCHAR(50) PRIMARY KEY,
    tier_id VARCHAR(50) NOT NULL,
    benefit_type ENUM('FREE_DELIVERY', 'DISCOUNT_PERCENTAGE', 'EXCLUSIVE_DEALS', 'EARLY_ACCESS', 'PRIORITY_SUPPORT') NOT NULL,
    value DECIMAL(10,2),
    category_id VARCHAR(50),
    is_active BOOLEAN DEFAULT true,
    FOREIGN KEY (tier_id) REFERENCES membership_tiers(id)
);

-- User Memberships
CREATE TABLE user_memberships (
    id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    plan_id VARCHAR(50) NOT NULL,
    tier_id VARCHAR(50) NOT NULL,
    status ENUM('ACTIVE', 'CANCELLED', 'EXPIRED', 'PAST_DUE') NOT NULL,
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    next_billing_date TIMESTAMP NOT NULL,
    auto_renew BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (plan_id) REFERENCES membership_plans(id),
    FOREIGN KEY (tier_id) REFERENCES membership_tiers(id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status)
);

-- Tier History
CREATE TABLE tier_history (
    id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    old_tier_id VARCHAR(50),
    new_tier_id VARCHAR(50) NOT NULL,
    reason ENUM('AUTO_UPGRADE', 'AUTO_DOWNGRADE', 'MANUAL_UPGRADE', 'MANUAL_DOWNGRADE') NOT NULL,
    criteria_met TEXT,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (old_tier_id) REFERENCES membership_tiers(id),
    FOREIGN KEY (new_tier_id) REFERENCES membership_tiers(id),
    INDEX idx_user_id (user_id),
    INDEX idx_changed_at (changed_at)
);

-- User Order Stats (Denormalized)
CREATE TABLE user_order_stats (
    user_id VARCHAR(50) PRIMARY KEY,
    order_count INT DEFAULT 0,
    total_order_value DECIMAL(10,2) DEFAULT 0,
    last_updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_last_updated (last_updated_at)
);

-- User Cohorts
CREATE TABLE user_cohorts (
    user_id VARCHAR(50) PRIMARY KEY,
    cohort_id VARCHAR(50) NOT NULL,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_cohort_id (cohort_id)
);

-- Cohorts
CREATE TABLE cohorts (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🎤 Interview Presentation Tips

### 1. **Start with Requirements Clarification**
- Ask about plan-tier relationship
- Clarify tier progression rules
- Ask about benefit application timing

### 2. **Emphasize Flexibility**
- Configurable criteria and benefits
- Separation of concerns (Plan vs Tier)
- Strategy pattern for extensibility

### 3. **Highlight Scalability**
- Denormalized stats for performance
- Background jobs for tier recalculation
- Caching strategy for benefits

### 4. **Show Tradeoffs**
- Explain why you chose denormalization
- Discuss when to use auto vs manual tier changes
- Mention eventual consistency tradeoffs

### 5. **Be Ready for Extensions**
- How to add new criteria types?
- How to handle tier downgrades on membership expiry?
- How to handle prorated billing on tier changes?

---

## 🔧 Extensions & Edge Cases

### 1. **Prorated Billing on Tier Change**
- If user upgrades mid-cycle, charge prorated difference
- If user downgrades, credit for remaining period

### 2. **Tier Lock Period**
- Prevent tier downgrade for X days after upgrade
- Business rule to prevent gaming

### 3. **Multiple Criteria Logic**
- Current: AND logic (all criteria must be met)
- Could support OR logic or complex expressions

### 4. **Tier Benefits Expiry**
- Some benefits might expire after X uses
- Track benefit usage per user

### 5. **Membership Gifting**
- Allow users to gift memberships
- Handle transfer of membership

### 6. **Family/Group Memberships**
- Shared membership across family members
- Different tier per family member

---

## ✅ Summary

This design provides:
- ✅ Flexible membership plans (Monthly/Quarterly/Yearly)
- ✅ Configurable tier system (Silver/Gold/Platinum)
- ✅ Multiple tier progression criteria (orders, value, cohort)
- ✅ Configurable benefits per tier
- ✅ Auto and manual tier management
- ✅ Audit trail for tier changes
- ✅ Scalable architecture with denormalization
- ✅ Strategy pattern for extensibility
- ✅ Integration points for checkout system

The system is designed to be maintainable, scalable, and flexible for future business requirements.
