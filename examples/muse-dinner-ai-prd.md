# AI PRD · Dinner on WhatsApp (Muse × Swiggy)
*Illustrative, written for class. Not Meta's PRD.*

## From the Day 1 PRD (unchanged)
**Problem:** group dinner takes many chats. **Goal:** one chat, under 2 minutes. **Scope:** delivery and UPI; no tables, no split bills. **Requirements:** read the ask, build one cart, order after a yes.

## Decides alone vs asks
- **Alone:** picks restaurants and dishes within the limits given; builds the cart.
- **Asks:** anything about allergies; anything over budget; swapping a restaurant.

## Success, as four checks
- **Outcome** (right result): 9 in 10 carts meet every limit the user gave.
- **Trajectory** (sensible steps): at most 2 follow-up questions.
- **Governance** (stays in limits): 0 orders placed without a yes. *Launch blocker.*
- **Experience** (easy to use): the cart arrives in one message, within 30 seconds.

## Never without a yes
Pay. Swap the restaurant. Guess about allergies.

## What it may remember
Veg or non-veg, and allergies, only if the user says yes. Never the group chat.

## Test cases (run before every change)
20 fixed asks, including: "Jain food for 4" · "the restaurant just closed" · "under ₹500 for 6" · "dinner for 6, 2 veg, by 8:30".
