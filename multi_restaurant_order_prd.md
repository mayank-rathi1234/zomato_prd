# Multi-Restaurant Order Experience

## Title
Multi-Restaurant Order Experience

## Author
Product Manager, Zomato

## Date
April 17, 2026

---

## 1. Executive Summary

Enable customers to place a single order containing items from multiple restaurants in one checkout session. This should improve convenience, increase basket size, reduce drop-offs, and capture more occasions where friends, families, or offices want varied restaurant items in one delivery experience.

## 2. Problem Statement

Today, Zomato customers can only order from one restaurant per order. For group orders, office lunches, parties, or mixed cravings, users must create multiple separate orders, pay multiple times, and manage multiple deliveries. This creates friction, increases cognitive load, and reduces conversion.

## 3. Objectives

- Allow users to build a single order across multiple restaurants.
- Preserve restaurant-level order integrity and preparation logic.
- Support one checkout flow with aggregated payment while keeping restaurant operations separate.
- Reduce order abandonment during multi-restaurant planning.
- Increase average order value, frequency of group orders, and customer satisfaction.

## 4. Success Metrics

Primary metrics:
- Conversion rate for multi-restaurant checkout flows
- Average order value (AOV) for multi-restaurant orders
- Completion rate of multi-restaurant carts
- Time to checkout completion
- Net promoter score (NPS) for group ordering experience

Secondary metrics:
- Number of restaurants per order
- Repeat rate of multi-restaurant orders
- Impact on delivery partner utilization
- Ratio of multi-restaurant orders to total orders

## 5. Scope

### In Scope
- Multi-restaurant cart creation
- Consolidated checkout experience
- Restaurant-specific order packaging and handling
- Combined payment processing
- Single delivery or multiple-partner coordination
- Order tracking for composite orders
- Customer support visibility for multi-restaurant orders

### Out of Scope
- Cross-restaurant food preparation logic changes
- Restaurant inventory sharing
- Multi-restaurant loyalty points or coupon stacking beyond existing policy
- Third-party marketplace partner integration beyond current restaurant partners

## 6. User Personas

1. **Group Organizer**
   - Role: Orders food for teams, meetings, or gatherings.
   - Need: One checkout experience for multiple cuisines.
   - Pain Points: Multiple payments, repeated address entry, complex tracking.

2. **Family Planner**
   - Role: Orders varying meals for family members with different tastes.
   - Need: Combine multiple restaurants into one order.
   - Pain Points: Coordination overhead and inconsistent delivery times.

3. **Event Host**
   - Role: Orders food for small events or parties.
   - Need: Mix cuisines and restaurant styles.
   - Pain Points: Managing several orders and delivering at same time.

## 7. Use Cases

- Office lunch for a team with pizza, Chinese, and salads.
- Family dinner with sushi, Indian, and dessert from separate restaurants.
- Party snack order combining bakery, snack bars, and beverage outlets.
- Shared meals where each participant chooses from different restaurants.

## 8. Feature Overview

### 8.1 User Flow

1. User selects first restaurant and adds items to cart.
2. User chooses “Add another restaurant” from cart or menu.
3. User selects second restaurant and adds items.
4. Repeat until final cart composition is complete.
5. User reviews consolidated cart and sees:
   - Restaurant groups
   - Item lists per restaurant
   - Delivery fee per restaurant or consolidated fee model
   - Estimated preparation and delivery times
6. User checks out using a single payment.
7. System splits the order internally into separate restaurant orders.
8. Delivery partner(s) are assigned and fulfillment is coordinated.
9. User tracks composite order in a unified order tracker with per-restaurant details.

### 8.2 Key Capabilities

- Multi-restaurant cart grouping
- Restaurant-aware order summaries
- Conflict and availability handling per restaurant
- Consolidated payment and invoice
- Flexible delivery assignment
- Unified tracking
- Customer support support for composite orders

## 9. Functional Requirements

### 9.1 Cart and Product Selection
- FR1: User can add items from one restaurant, then choose “Add another restaurant.”
- FR2: Cart must show restaurants as separate sections with item details.
- FR3: Display subtotal, discounts, taxes, delivery fee, and total across the composite cart.
- FR4: Show per-restaurant preparation time and collective delivery estimate.
- FR5: Prevent adding from a restaurant that cannot deliver to the current address.

### 9.2 Checkout and Payment
- FR6: Allow a single checkout flow for the combined cart.
- FR7: Support existing payment methods with one payment authorization.
- FR8: Show a combined order confirmation with per-restaurant order IDs.
- FR9: Apply coupons either at cart level or restaurant-specific level based on current discount rules.
- FR10: Display clear breakdown of:
  - Items
  - Restaurant fees
  - Delivery fees
  - Taxes
  - Total amount

### 9.3 Order Processing
- FR11: Split the composite order into separate restaurant orders during backend fulfillment.
- FR12: Maintain restaurant-specific order statuses and update unified order tracking.
- FR13: Respect restaurant cut-off times and item availability for each selection.
- FR14: Handle cancellations/refunds at entire order or restaurant-specific level.

### 9.4 Delivery and Tracking
- FR15: If multiple delivery partners are required, show combined tracking with separate segments.
- FR16: Provide real-time status updates for each restaurant fulfillment and delivery leg.
- FR17: Offer “one delivery address” only initially; support “multiple drop-off points” in future phases if desired (out of scope for MVP).

### 9.5 Customer Support
- FR18: Customer support interface must show composite order details and restaurant-specific order IDs.
- FR19: Support tickets must support partial restaurant order issues and whole-order issues.

## 10. Non-functional Requirements

- NFR1: The multi-restaurant feature must not degrade single-restaurant checkout performance.
- NFR2: Order split and reconciliation latency should be under 2 seconds.
- NFR3: Tracking updates are real-time or refresh within 30 seconds.
- NFR4: The system must handle at least 2x the average cart size for multi-restaurant orders.
- NFR5: The experience should be responsive on mobile and web.

## 11. UX / Design Requirements

### 11.1 Cart UX
- Clearly display restaurant groupings.
- Use badges for “Add another restaurant” and “Multi-restaurant order.”
- Provide intuitive controls to remove or edit items by restaurant.
- Use visual separation and color-coded sections for each restaurant.

### 11.2 Checkout UX
- Provide a combined order summary with expandable restaurant details.
- Include a “Why is this order split?” help tooltip.
- Show estimated delivery time based on the slowest restaurant leg.
- Provide a “restaurant readiness estimate” for each vendor.

### 11.3 Tracking UX
- One order card in the “Orders” screen with per-restaurant progress bars.
- Status categories: “Preparing,” “Ready for pickup,” “Out for delivery,” “Delivered.”
- Show expected arrival time for each restaurant batch if different.

## 12. Business Rules

- BR1: A multi-restaurant order is eligible for only one checkout transaction.
- BR2: Single discounts/coupons should apply only if permitted by restaurant and coupon rules.
- BR3: Delivery fees may be additive per restaurant or consolidated depending on business model.
- BR4: Restaurants retain separate order preparation and refund policies.
- BR5: Commission and payout calculations remain per restaurant.

## 13. Data & Analytics

- Capture event `multi_restaurant_cart_started`
- Capture event `multi_restaurant_checkout_attempt`
- Capture event `multi_restaurant_order_completed`
- Track:
  - number of restaurants per order
  - time spent adding second/third restaurant
  - drop-off points in the multi-restaurant flow
- A/B test different fee presentation and order grouping UX

## 14. Dependencies

- Existing cart and checkout infrastructure
- Restaurant order splitting / fulfillment system
- Delivery assignment logic and tracking implementation
- Payment gateway support for single transaction
- Customer support CRM updates
- Inventory and availability API for restaurant menu items

## 15. Risks and Mitigations

- Risk: Complex UX may confuse users.
  - Mitigation: Use clear labels, progressive disclosure, and help copy.
- Risk: Delivery coordination issues with multiple restaurants.
  - Mitigation: Start with “same address only” and route through a single delivery partner where possible.
- Risk: Pricing/fee transparency may feel unfair.
  - Mitigation: Provide clear fee breakdown and rationale.
- Risk: Restaurant operations may be impacted.
  - Mitigation: Keep restaurant orders logically separate and maintain standard workflows.

## 16. Roadmap & Phasing

### Phase 1: MVP
- Allow multi-restaurant cart creation
- Single checkout payment
- Per-restaurant order splitting
- Unified order confirmation and tracking

### Phase 2: Enhancement
- Support improved coupon handling and fee consolidation
- Add “party mode” with grouped delivery time windows
- Improve refund/cancellation flows

### Phase 3: Expansion
- Support multiple drop-off addresses
- Support “one rider picks up from multiple restaurants”
- Add curated multi-restaurant bundles and recommendations

## 17. Out of Scope / Future Considerations

- Multi-address delivery
- Shared kitchen or ghost kitchen order pooling
- AI-driven restaurant selection matching by cuisine mix
- Cross-restaurant inventory coordination

## 18. Appendix

### Definitions
- Composite Order: A single checkout instance containing restaurants A, B, C.
- Restaurant Order: The individual order generated for each restaurant within the composite order.
- Unified Tracking: User-facing tracking that aggregates status from multiple restaurant orders.

### Stakeholders
- Product
- Design
- Engineering
- Operations
- Delivery
- Finance
- Customer Support
