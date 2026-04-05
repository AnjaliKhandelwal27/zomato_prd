# Product Requirements Document (PRD)
## Multi-Restaurant Single Order Feature

**Document Version:** 1.0  
**Last Updated:** April 5, 2026  
**Prepared For:** Zomato Product Team  
**Feature Owner:** [Product Manager Name]  
**Status:** Draft

---

## 1. Executive Summary

This document outlines the requirements and specifications for implementing a **Multi-Restaurant Single Order** feature on Zomato. This feature enables users to browse, select, and purchase food items from multiple restaurants within a single checkout transaction, providing a more convenient and efficient ordering experience.

**Key Benefit:** Users can consolidate multiple restaurant orders into one delivery, reducing delivery fees, consolidation time, and improving overall user satisfaction and order frequency.

---

## 2. Problem Statement

### Current State
- Users can only order from one restaurant per transaction
- If a user wants items from multiple restaurants, they must:
  - Complete multiple separate orders
  - Pay multiple delivery fees
  - Wait for multiple deliveries at different times
  - Manage multiple payment transactions

### Impact
- **User Friction:** Increased checkout friction and cart abandonment
- **Reduced Order Value:** Users may abandon multi-restaurant desires
- **Lower Frequency:** Inconvenience reduces order frequency
- **Competitive Gap:** Competitors (Swiggy, DoorDash) offer similar features
- **Lost Revenue:** Delivery fee optimization and increased basket size

---

## 3. Goals & Objectives

### Primary Goals
1. **Increase Order Value:** Enable higher average order values through multi-restaurant aggregation
2. **Improve User Experience:** Reduce friction in multi-restaurant ordering scenarios
3. **Increase Order Frequency:** Make the platform stickier by solving real user needs
4. **Competitive Parity:** Match competitor offerings in multi-restaurant ordering

### Secondary Goals
1. **Reduce Delivery Costs:** Optimize delivery partner routing for multi-stop orders
2. **Increase Partner Participation:** Enable restaurant partners to capture more share of multi-order opportunities
3. **Data Insights:** Gain behavioral data on cross-restaurant ordering patterns
4. **Network Effects:** Increase platform stickiness through collective ordering

### Success Metrics
- **Adoption:** 30% of active users trying the feature within 3 months
- **Conversion:** 15% of users with multi-restaurant carts completing purchase
- **AOV:** 40% increase in average order value for multi-restaurant orders
- **Frequency:** 20% increase in weekly order frequency
- **Retention:** 5% improvement in 30-day retention

---

## 4. Scope

### In Scope
- Multi-restaurant item selection and cart management
- Unified checkout experience
- Single payment transaction for multiple restaurants
- Order tracking for aggregated orders
- Delivery logistics optimization
- Restaurant partner communication (order assignment)
- User interface updates across web and mobile apps

### Out of Scope (Phase 1)
- Multi-restaurant loyalty points consolidation
- Cross-restaurant combo deals
- Restaurant delivery consensus (all restaurants deliver to same location)
- Scheduled delivery coordination across restaurants
- Advanced filtering by delivery time across partners
- Multi-restaurant refund/return management (handled per-restaurant)

---

## 5. Target Users

### Primary Users
- **Convenience-focused users:** Want to order from multiple places without friction
- **Budget-conscious users:** Want to minimize delivery fees
- **Group orders:** Friends/colleagues ordering together from different preferences
- **Meal planners:** Ordering complimentary items (e.g., main + dessert from different places)

### User Segments
- Age: 18-45 years old
- Tech-savvy, active platform users
- Urban centers with high restaurant density
- Regular users with 4+ orders/month

---

## 6. Feature Overview

### 6.1 Core Feature Description

The Multi-Restaurant Single Order feature allows users to:
1. Browse restaurants and add items from multiple restaurants to a single cart
2. View consolidated cart with items grouped by restaurant
3. Complete a unified checkout process with a single payment
4. Track the aggregated order with status updates from each restaurant
5. Manage deliveries coordinated to arrive within a specified window

### 6.2 Key Features

#### A. Multi-Restaurant Cart Management
- **Smart Cart Display:**
  - Items grouped by restaurant
  - Expandable/collapsible restaurant sections
  - Quick restaurant view for address and cuisine
  - Ability to add more items from same/different restaurants without checkout
  
- **Add to Cart Workflow:**
  - "Add to Cart" button available on any restaurant page
  - Confirmation dialog if adding from different restaurant
  - Option to save cart or checkout immediately
  - Cart persists across app sessions

- **Cart Editing:**
  - Edit quantities per item
  - Remove individual items or entire restaurant
  - Modify special instructions per item
  - View real-time subtotal by restaurant

#### B. Unified Checkout Experience
- **eligibility checks:**
  - Verify all restaurants can deliver to selected address
  - Confirm delivery time compatibility (restaurants on same delivery route)
  - Check restaurant operating hours
  - Validate minimum order value per restaurant (if applicable)

- **Single Payment Process:**
  - Aggregated bill breakdown by restaurant
  - Clear itemization and pricing
  - Taxes and platform fees calculation
  - Single payment method selection
  - Promo code application across entire order

- **Delivery Options:**
  - Consolidated delivery window (e.g., "45-55 minutes")
  - Option to receive all items together or separately
  - Delivery location confirmation
  - Special delivery instructions

#### C. Cost Optimization
- **Delivery Fee Logic:**
  - Single base delivery fee for aggregated orders
  - Potential discounts for multi-restaurant orders (promotional)
  - Transparent fee breakdown

- **Packaging & Convenience Fee:**
  - Per restaurant or aggregated based on number of restaurants
  - Clearly communicated to user

#### D. Order Management & Tracking
- **Unified Order View:**
  - Single order ID for multi-restaurant order
  - Status tracker showing:
    - Restaurant preparation status
    - Delivery partner assignment
    - Real-time location tracking
    - Estimated delivery time

- **Per-Restaurant Tracking:**
  - Ability to drill down into individual restaurant order status
  - Individual restaurant ratings/feedback collection

- **Notifications:**
  - Order confirmed (single notification for entire order)
  - Restaurant started preparing (per restaurant)
  - Order ready for pickup
  - Delivery partner assigned
  - Out for delivery
  - Delivered

#### E. Special Handling for Multi-Restaurant Orders

- **Restaurant Synchronization:**
  - Trigger order delivery pickup when all restaurants have prepared
  - Prevent partial deliveries unless explicitly allowed
  - Handle restaurant delays with user communication

- **Refunds & Cancellations:**
  - Allow cancellation per restaurant within grace period
  - Refund calculation per restaurant
  - Handle partial order refunds transparently

- **Issues Resolution:**
  - Support team visibility into multi-restaurant context
  - Easy escalation to specific restaurant
  - Clear attribution for quality/timing issues

---

## 7. User Stories & Acceptance Criteria

### User Story 1: Browse and Add Items from Multiple Restaurants
```
As a user planning a group meal,
I want to select items from different restaurants
So that I can order everything together without multiple checkouts.

Acceptance Criteria:
- User can navigate to any restaurant and add items to cart
- If cart contains items from another restaurant, system shows confirmation
- User can view cart with items from multiple restaurants
- Items are clearly grouped by restaurant in the cart
```

### User Story 2: Unified Checkout
```
As a user with a multi-restaurant cart,
I want to proceed to checkout without removing any items,
So that I can complete my order with a single payment.

Acceptance Criteria:
- All restaurants' items proceed to checkout together
- Checkout shows itemization by restaurant
- Single payment method is used
- User sees aggregated delivery time estimate
```

### User Story 3: Verify Multi-Restaurant Feasibility
```
As a system,
I want to verify all restaurants can deliver to the address,
So that we don't create impossible orders.

Acceptance Criteria:
- System checks delivery zones for all restaurants
- System checks restaurant operating hours
- System checks minimum order values
- System alerts user if order is not feasible
```

### User Story 4: Optimize Delivery
```
As a delivery partner,
I want to collect from multiple restaurants in sequence
Then deliver to the user location,
So that I can efficiently complete multi-restaurant orders.

Acceptance Criteria:
- Order contains pickup sequence (optimal route)
- Restaurants are notified of pickup order
- Delivery partner app shows all pickup locations
- User sees single consolidated tracker
```

### User Story 5: Track Multi-Restaurant Order
```
As a user,
I want to see real-time status of my multi-restaurant order,
So that I know when my food will arrive.

Acceptance Criteria:
- Single order tracking screen shows all restaurants' progress
- User sees consolidated delivery time estimate
- System shows which restaurants are ready/preparing
- Notifications inform about order milestones
```

### User Story 6: Handle Order Issues
```
As a user with an issue in one restaurant's portion,
I want to report and resolve it without affecting other restaurants,
So that I'm not blocked from receiving the rest of my order.

Acceptance Criteria:
- User can report issue specific to one restaurant
- Refund can be processed for specific restaurant
- Other restaurants' orders proceed normally
- Support team can track full multi-restaurant context
```

---

## 8. Technical Requirements

### 8.1 Backend Architecture

#### Database Schema Changes
- **OrderAggregation Table:**
  - `aggregated_order_id` (unique)
  - `user_id`
  - `delivery_address_id`
  - `total_amount`
  - `delivery_fee`
  - `tax`
  - `platform_fee`
  - `payment_method_id`
  - `status` (ordered, confirmed, preparing, ready, picked_up, delivered)
  - `created_at`, `updated_at`

- **AggregatedOrderRestaurants Table:**
  - `aggregated_order_id` (FK)
  - `restaurant_id` (FK)
  - `restaurant_order_id` (unique order per restaurant)
  - `restaurant_status`
  - `estimated_ready_time`
  - `subtotal`
  - `taxes`

- **DeliveryRoute Table:**
  - `aggregated_order_id` (FK)
  - `delivery_partner_id` (FK)
  - `pickup_sequence` (ordered list of restaurants)
  - `estimated_delivery_time`
  - `route_status`

#### API Endpoints
1. **Add to Cart (Multi-Restaurant)**
   - `POST /api/v1/cart/add-item`
   - Request: `{user_id, restaurant_id, item_id, quantity, special_instructions}`
   - Response: `{cart_id, items_count, eligible_for_multi_restaurant}`

2. **Validate Multi-Restaurant Order**
   - `POST /api/v1/orders/validate-multi-restaurant`
   - Request: `{cart_id, delivery_address}`
   - Response: `{is_valid, eligible_restaurants, ineligible_restaurants, reasons}`

3. **Create Multi-Restaurant Order**
   - `POST /api/v1/orders/create-multi-restaurant`
   - Request: Full order details
   - Response: `{aggregated_order_id, restaurants_orders, delivery_eta}`

4. **Assign Delivery Route**
   - `POST /api/v1/deliveries/assign-multi-restaurant`
   - Request: `{aggregated_order_id}`
   - Response: `{delivery_partner_id, pickup_sequence, route}`

5. **Track Multi-Restaurant Order**
   - `GET /api/v1/orders/{aggregated_order_id}/track`
   - Response: `{overall_status, restaurants[{status, ready_time}], delivery_partner_location}`

### 8.2 Delivery Logistics

#### Route Optimization
- **Algorithm:** Use TSP (Traveling Salesman Problem) solver for optimal pickup sequence
- **Input:** Multiple restaurant locations, delivery location
- **Output:** Optimal pickup order minimizing travel time
- **Libraries:** Google OR-Tools or similar

#### Delivery Partner Matching
- **Selection Criteria:**
  - Availability to multi-stop route
  - Vehicle capacity (insulated bag for multiple restaurants)
  - Historical performance with multi-restaurant orders
  - Current location proximity to first restaurant

#### Timing Synchronization
- **Coordination Logic:**
  - Don't dispatch delivery partner until all restaurants report "ready"
  - Acceptable grace period: 5-10 minutes for final restaurant
  - Notify restaurants of pickup ETA
  - Track actual pickup times

### 8.3 Frontend Architecture

#### Mobile App Changes
- **New Cart UI Component:**
  - Multi-restaurant cart display
  - Restaurant expansion/collapse
  - Quick add more from restaurant button

- **Checkout Flow:**
  - New UI screens for multi-restaurant checkout
  - Restaurant-wise itemization
  - Address verification for all restaurants
  - Aggregate cost breakdown

- **Order Tracking UI:**
  - Consolidated tracker showing all restaurants
  - Real-time delivery partner location
  - Per-restaurant status dots/indicators

#### Web App Changes
- Similar UI components adapted for web experience
- Responsive design for multi-restaurant cart
- Simplified multi-step checkout

### 8.4 Integration Points

#### Payment Gateway
- Ensure single payment transaction captures full order amount
- Cross-restaurant settlement logic in backend

#### Notifications Service
- Triggered by order status changes
- Aggregated order context for messages
- Per-restaurant notifications for restaurants

#### Analytics & Logging
- Log all multi-restaurant order events
- Track performance metrics
- Troubleshooting logs for failed multi-restaurant validations

---

## 9. User Experience & Design

### 9.1 User Journey

```
1. Discovery
   - Home screen highlights multi-restaurant shopping option
   - "Order from Multiple Restaurants" CTA
   
2. Selection
   - Browse restaurants independently
   - Add items from different restaurants
   - Confirmation on cross-restaurant add
   
3. Cart Review
   - View cart organized by restaurant
   - Edit items or add more restaurants
   - See estimated time and cost
   
4. Checkout
   - Address validation for all restaurants
   - Review aggregated order
   - Apply promo codes
   
5. Payment
   - Single payment for full order
   - Failure handling with user messaging
   
6. Tracking
   - Single order tracker
   - Restaurant-wise progress visibility
   - Delivery partner location
   
7. Delivery & Resolution
   - Receive items
   - Rate each restaurant separately
   - In-app reporting if issues
```

### 9.2 Key Screens (Mobile)

#### Screen 1: Multi-Restaurant Cart
```
┌─────────────────────────────────┐
│ Your Cart                    ✕   │
├─────────────────────────────────┤
│ 🍕 Pizza Palace               ▼ │
│   └ Margherita Pizza (1)      1 │
│   └ Garlic Bread (1)          1 │
│   Subtotal: ₹250              │
│                               │
│ 🍔 Burger King                ▼ │
│   └ Whopper (2)               2 │
│   └ Fries (1)                 1 │
│   Subtotal: ₹450              │
│                               │
├─────────────────────────────────┤
│ Delivery Fee: ₹40              │
│ Platform Fee: ₹20              │
│ Tax: ₹60                       │
│ TOTAL: ₹820                    │
├─────────────────────────────────┤
│ [Add More Items]  [Checkout]   │
└─────────────────────────────────┘
```

#### Screen 2: Multi-Restaurant Checkout
```
┌─────────────────────────────────┐
│ Order Review                     │
├─────────────────────────────────┤
│ Delivery To: 123 Main St      ✓ │
│ Delivery In: 45-55 mins         │
│                                 │
│ Items (from 2 restaurants)      │
│ └ Pizza Palace: ₹250           │
│ └ Burger King: ₹450            │
│ Delivery: ₹40                  │
│ Taxes: ₹60                     │
│ Platform Fee: ₹20              │
│                                 │
│ TOTAL: ₹820                    │
├─────────────────────────────────┤
│ Promo Code: [___________]      │
│ Payment: Saved Card ****4242   │
│                                 │
│ [  Place Order  ]              │
└─────────────────────────────────┘
```

#### Screen 3: Multi-Restaurant Tracking
```
┌─────────────────────────────────┐
│ Order #ORD123456                │
├─────────────────────────────────┤
│ 🍕 Pizza Palace                │
│   ⊙ Confirmed  ⊙ Preparing     │
│   Estimated: 12:45 PM          │
│                                 │
│ 🍔 Burger King                 │
│   ⊙ Confirmed  ⊙ Preparing     │
│   Estimated: 12:50 PM          │
│                                 │
├─────────────────────────────────┤
│ 📍 Delivery Partner             │
│    Arjun K - 4.8 ⭐            │
│    [Map showing real-time loc]  │
│    🚗 Picking up from Pizza     │
│    Palace (8 mins away)         │
│                                 │
│ Estimated Arrival: 12:55-1:05  │
├─────────────────────────────────┤
│ [Report Issue]  [Chat Support]  │
└─────────────────────────────────┘
```

### 9.3 Notification Strategy

| Event | Notification | Timing |
|-------|--------------|--------|
| Order Placed | "Multi-restaurant order confirmed" | Immediate |
| 1st Restaurant Cooking | "Pizza Palace is preparing your food" | Immediate |
| 2nd Restaurant Cooking | "Burger King is preparing your food" | Immediate |
| Both Ready | "Your order is ready for pickup" | When last one ready |
| Partner Assigned | "Arjun assigned to your order" | Immediate after assignment |
| Partner at Restaurant | "Delivery partner arriving at Pizza Palace" | Real-time |
| Partner Out For Delivery | "Your order is on the way" | When left last restaurant |
| Delivered | "Order delivered" | Upon delivery |

---

## 10. Constraints & Assumptions

### Constraints
1. **Delivery Zone:** All restaurants must be in overlapping delivery zones
2. **Operating Hours:** All restaurants must be open during order time
3. **Minimum Order Value:** Each restaurant's minimum order value must be met
4. **Delivery Coordination:** Estimated delivery time is maximum of individual prep times + delivery time
5. **Payment:** Single payment method for entire order
6. **Refunds:** Per-restaurant refund processing if order fails

### Assumptions
1. Delivery partner has vehicle capacity for multiple restaurant orders
2. Route optimization reduces delivery time by 15-25%
3. Multi-restaurant orders will have 10-15% higher AOV
4. Restaurant partners will adopt feature immediately with no additional incentive
5. Minimal fraud/abuse in multi-restaurant ordering

---

## 11. Data Privacy & Security

### Data Handling
- **PII Protection:** User addresses, phone numbers encrypted and securely shared only with restaurants
- **Payment Security:** No raw card data stored; PCI-DSS compliance via payment gateway
- **Order Data:** Encrypted end-to-end
- **Audit Logs:** Complete audit trail for multi-restaurant order lifecycle

### Compliance
- GDPR compliance for EU users
- Data residency adherence
- Right to be forgotten implementation

---

## 12. Monetization & Business Model

### Revenue Impact
- **Increased Delivery Fees:** Single fee (vs multiple) but higher conversion = net gain
- **Platform Fee:** Percentage of each restaurant's subtotal (unchanged)
- **Promo Code Strategy:** Limited multi-restaurant specific promos to manage CAC
- **Premium Feature:** Consider premium tier for guaranteed delivery time windows

### Incentive Structure
- **Restaurant Partner Incentive:** 1-2% bonus for participating in multi-restaurant delivery
- **User Incentive:** ₹50 voucher for first 3 multi-restaurant orders
- **Delivery Partner Incentive:** Flat ₹30-50 bonus for completing multi-restaurant deliveries

---

## 13. Success Metrics & KPIs

### Adoption Metrics
| Metric | Target | Timeline |
|--------|--------|----------|
| % Users with Multi-Restaurant Cart | 25-30% | 3 months |
| % Users Attempting Feature | 15-20% | 3 months |
| Multi-Restaurant Order Frequency | 2-3 per user/month | 6 months |

### Business Metrics
| Metric | Current | Target |
|--------|---------|--------|
| Average Order Value | ₹450 | ₹630 (+40%) |
| Delivery Fee per Order | ₹30 | ₹35 |
| Order Frequency | 2.5x/month | 3.2x/month |
| 30-Day Retention | 62% | 67% |
| Customer Lifetime Value | ₹15,000 | ₹19,500 |

### Quality Metrics
| Metric | Target |
|--------|--------|
| Multi-Restaurant Order Success Rate | >98% |
| On-Time Delivery | >92% |
| User Satisfaction (CSAT) | >4.2/5 |
| Issues per Order | <2% |

### Operational Metrics
| Metric | Target |
|--------|--------|
| Average Prep Time Variance | <10 mins |
| Delivery Route Optimization Time Savings | 15-25% |
| Restaurant Partner Adoption | >80% |

---

## 14. Implementation Plan

### Phase 1: MVP (Weeks 1-8)
**Goal:** Launch multi-restaurant ordering with core features
- **Weeks 1-2:** Backend infrastructure, database schema
- **Weeks 3-4:** API development and testing
- **Weeks 5-6:** Mobile app UI and integration
- **Weeks 7-8:** QA and beta testing with limited users
- **Deliverables:** MVP feature available to 5-10% of users

### Phase 2: Optimization (Weeks 9-16)
**Goal:** Performance tunning and route optimization
- **Weeks 9-10:** Route optimization algorithm implementation
- **Weeks 11-12:** Delivery partner app updates
- **Weeks 13-14:** Analytics and monitoring setup
- **Weeks 15-16:** Performance optimization and bug fixes
- **Deliverables:** Feature rollout to 100% of users

### Phase 3: Enhancements (Weeks 17-24)
**Goal:** Add advanced features based on user feedback
- **Week 17-18:** Cross-restaurant promos and combos
- **Week 19-20:** Loyalty points aggregation
- **Week 21-22:** Advanced filtering and search
- **Week 23-24:** A/B testing of UI variations
- **Deliverables:** Enhanced feature set with promos

### Resources Required
- **Backend Engineers:** 3-4 FTE
- **Mobile Engineers:** 2-3 FTE
- **QA Engineers:** 2 FTE
- **Product Manager:** 1 FTE
- **Designer:** 1 FTE
- **Data Analyst:** 0.5 FTE

---

## 15. Risk Analysis & Mitigation

### Risk 1: Operational Complexity
**Impact:** High  
**Probability:** Medium  
**Description:** Managing multi-restaurant orders increases operational complexity

**Mitigation:**
- Start with limited zone coverage to understand operational impact
- Invest in route optimization tools early
- Build comprehensive monitoring and alerting
- Clear escalation procedures for multi-restaurant issues

### Risk 2: Delivery Partner Friction
**Impact:** High  
**Probability:** Medium  
**Description:** Delivery partners reluctant to handle multi-restaurant orders

**Mitigation:**
- Provide financial incentives (₹30-50 bonus)
- Optimize route to minimize travel
- Provide clear in-app guidance
- Collect feedback and iterate

### Risk 3: Quality Issues
**Impact:** Medium  
**Probability:** Medium  
**Description:** Multi-stop pickups can lead to food quality degradation

**Mitigation:**
- Insulated bags with ice packs mandatory
- Prioritize restaurants based on item type
- Monitor order temps with IoT sensors (future)
- Clear user expectations on timing

### Risk 4: Restaurant Partner Resistance
**Impact:** Medium  
**Probability:** Medium  
**Description:** Restaurants may not want to participate

**Mitigation:**
- Position as incremental order opportunity (no cannibal)
- Provide training and support
- Financial incentives for participation
- Data showing improved order frequency

### Risk 5: Payment Failures
**Impact:** Medium  
**Probability:** Low  
**Description:** Single payment failure impacts entire multi-restaurant order

**Mitigation:**
- Test payment gateway extensively
- Implement retry logic
- Clear error messaging
- Support team escalation process

### Risk 6: User Confusion
**Impact:** Low  
**Probability:** Medium  
**Description:** Users confused by new multi-restaurant flow

**Mitigation:**
- Comprehensive onboarding tutorial
- Clear UI labeling and instructions
- Helpful tooltips and explanations
- In-app help and support

### Risk 7: Data Privacy Concerns
**Impact:** High  
**Probability:** Low  
**Description:** Privacy concerns with sharing address with multiple restaurants

**Mitigation:**
- Transparent privacy policy
- Encryption of sensitive data
- Clear user communication
- Opt-in feature with clear benefits

### Risk 8: Scalability Issues
**Impact:** High  
**Probability:** Low  
**Description:** System performance degradation with multi-restaurant orders

**Mitigation:**
- Early performance load testing
- Database optimization
- Caching strategies
- Horizontal scaling ready

---

## 16. Rollout Strategy

### User Rollout
**Phase 1 (Week 1-4):** Beta Testing
- 5,000 opted-in power users
- Collect feedback through surveys and app analytics
- Monitor quality and operational metrics

**Phase 2 (Week 5-8):** Limited Rollout
- 50,000 users in top 5 metros
- Monitor adoption and fix issues
- Restaurant and delivery partner feedback

**Phase 3 (Week 9-12):** Broad Rollout
- 100% user base in top 10 metros
- Full feature activation
- Scale monitoring

**Phase 4 (Week 13+):** Expansion
- Rollout to Tier 2 and Tier 3 cities
- International markets if applicable

### Restaurant Partner Rollout
- **Week 1:** Outreach to top 100 restaurants in pilot zones
- **Week 2:** Training and documentation
- **Week 3:** Feature activation with incentives
- **Week 4+:** Expand to more restaurants based on adoption

---

## 17. Post-Launch Support

### Support Strategy
1. **Operational Support:**
   - Dedicated support team for multi-restaurant orders
   - Priority ticketing for aggregated orders
   - Quick escalation procedures

2. **User Support:**
   - FAQ section in app
   - Chatbot training on multi-restaurant queries
   - In-app guided tours

3. **Monitoring:**
   - Real-time dashboards for order success rates
   - Alerts for anomalies
   - Performance tracking

### Feedback Collection
- **In-App Survey:** Post-delivery feedback form
- **User Research:** Monthly user testing sessions
- **Analytics:** Track feature usage and drop-offs
- **Net Promoter Score (NPS):** Monthly tracking

---

## 18. Future Enhancements

### Short Term (3-6 months)
1. Cross-restaurant combo deals
2. Loyalty points aggregation
3. Scheduled delivery coordination
4. Advanced filtering by aggregate delivery time
5. Restaurant queue management

### Medium Term (6-12 months)
1. AR-based food preview
2. Dietary preference aggregation
3. Nutrition info for multi-restaurant meals
4. Gift card multi-restaurant purchase
5. Subscription boxes from multiple merchants

### Long Term (12+ months)
1. AI-powered restaurant recommendations for multi-restaurant orders
2. Group ordering with split payments
3. Catering from multiple vendors
4. Smart fridge integration
5. Blockchain-based order tracking

---

## 19. Appendix

### A. Glossary
- **Aggregated Order:** Single order containing items from multiple restaurants
- **TSP:** Traveling Salesman Problem - optimization algorithm
- **AOV:** Average Order Value
- **CSAT:** Customer Satisfaction Score
- **KPI:** Key Performance Indicator
- **SLA:** Service Level Agreement
- **PII:** Personally Identifiable Information

### B. References
- Competitor analysis: Swiggy Multi-Restaurant, DoorDash Multi-Merchant
- User research findings: [Link to research document]
- Technical architecture docs: [Link to architecture]
- Design mockups: [Link to design files]

### C. Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [Name] | _________ | _____ |
| Engineering Lead | [Name] | _________ | _____ |
| Design Lead | [Name] | _________ | _____ |
| Operations Lead | [Name] | _________ | _____ |

### D. Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Apr 5, 2026 | [PM Name] | Initial PRD creation |

---

## 20. Quick Reference: Feature Comparison Table

| Feature | Single Restaurant | Multi-Restaurant |
|---------|-------------------|------------------|
| Restaurants per Order | 1 | 2-5 |
| Checkout Flows | Single | Single (unified) |
| Payment Transactions | 1 | 1 (aggregated) |
| Delivery Fee Model | Per-restaurant | Consolidated |
| Delivery Partners | 1 | 1 (multi-stop) |
| Order Tracking | Single | Unified with restaurant progress |
| Estimated Time | Individual | Maximum + delivery time |
| Refund Handling | Simple | Per-restaurant |

---

**End of Document**

---

*This PRD is a living document and should be updated as the feature evolves through development and market feedback.*
