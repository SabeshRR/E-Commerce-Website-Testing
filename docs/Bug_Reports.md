# 🐛 Bug Reports - E-Commerce Website Testing

## Summary Dashboard

| Severity | Count | Status |
|----------|-------|--------|
| 🔴 Critical | 2 | Fixed |
| 🟠 High | 5 | Fixed |
| 🟡 Medium | 5 | 4 Fixed, 1 Open |
| 🟢 Low | 3 | 2 Fixed, 1 Deferred |
| **Total** | **15** | **13 Fixed** |

---

## Critical Bugs 🔴

### BUG-001: Payment Failure Not Notifying User
| Field | Details |
|-------|---------|
| **ID** | BUG-001 |
| **Module** | Checkout |
| **Severity** | 🔴 Critical |
| **Priority** | P1 |
| **Reported Date** | Jan 15, 2026 |
| **Status** | ✅ Fixed |

**Description:**  
When payment gateway returns failure, the system shows blank screen instead of error message.

**Steps to Reproduce:**
1. Add items to cart
2. Proceed to checkout
3. Enter invalid card details (4000000000000002)
4. Submit payment

**Expected Result:**  
Error message: "Payment failed. Please try again."

**Actual Result:**  
Blank white screen with no feedback

**Screenshot:**  
![Payment Failure Screenshot](../screenshots/bug-001.png)

**Resolution:**  
Added proper error handling for payment gateway responses.

---

### BUG-002: SQL Injection Vulnerability in Search
| Field | Details |
|-------|---------|
| **ID** | BUG-002 |
| **Module** | Search |
| **Severity** | 🔴 Critical |
| **Priority** | P1 |
| **Reported Date** | Jan 16, 2026 |
| **Status** | ✅ Fixed |

**Description:**  
Search input not properly sanitized, allowing SQL injection attacks.

**Steps to Reproduce:**
1. Navigate to search bar
2. Enter: `'; DROP TABLE products; --`
3. Press Enter

**Expected Result:**  
Input should be sanitized, show "No results found"

**Actual Result:**  
Database error displayed with table information

**Resolution:**  
Implemented parameterized queries and input sanitization.

---

## High Priority Bugs 🟠

### BUG-003: Cart Items Lost After Logout
| Field | Details |
|-------|---------|
| **ID** | BUG-003 |
| **Module** | Shopping Cart |
| **Severity** | 🟠 High |
| **Priority** | P2 |
| **Status** | ✅ Fixed |

**Description:**  
Cart items are not persisted when user logs out and logs back in.

**Steps to Reproduce:**
1. Login to account
2. Add 3 items to cart
3. Logout
4. Login again

**Expected:** Cart should retain items  
**Actual:** Cart is empty

**Resolution:**  
Fixed session handling to sync cart with database.

---

### BUG-004: Price Calculation Error with Discount
| Field | Details |
|-------|---------|
| **ID** | BUG-004 |
| **Module** | Cart |
| **Severity** | 🟠 High |
| **Priority** | P2 |
| **Status** | ✅ Fixed |

**Description:**  
Discount percentage calculated on discounted price instead of original price.

**Steps to Reproduce:**
1. Add item priced at ₹1000
2. Apply 20% discount code
3. Observe final price

**Expected:** ₹800 (20% of 1000 = 200 off)  
**Actual:** ₹640 (discount applied twice)

---

### BUG-005: Checkout Button Enabled with Empty Cart
| Field | Details |
|-------|---------|
| **ID** | BUG-005 |
| **Module** | Checkout |
| **Severity** | 🟠 High |
| **Priority** | P2 |
| **Status** | ✅ Fixed |

**Description:**  
Users can click checkout with no items in cart, causing 500 error.

---

### BUG-006: Order Confirmation Email Not Sent
| Field | Details |
|-------|---------|
| **ID** | BUG-006 |
| **Module** | Notifications |
| **Severity** | 🟠 High |
| **Priority** | P2 |
| **Status** | ✅ Fixed |

**Description:**  
After successful order placement, confirmation email is not triggered.

---

### BUG-007: Product Image Not Loading on Slow Network
| Field | Details |
|-------|---------|
| **ID** | BUG-007 |
| **Module** | Product Catalog |
| **Severity** | 🟠 High |
| **Priority** | P2 |
| **Status** | ✅ Fixed |

**Description:**  
Product images break and show alt text on 3G network speeds.

**Resolution:**  
Implemented lazy loading and image optimization.

---

## Medium Priority Bugs 🟡

### BUG-008: Password Strength Indicator Missing
| Field | Details |
|-------|---------|
| **ID** | BUG-008 |
| **Module** | Registration |
| **Severity** | 🟡 Medium |
| **Priority** | P3 |
| **Status** | ✅ Fixed |

**Description:**  
No visual indicator for password strength during registration.

---

### BUG-009: Search Results Pagination Not Working
| Field | Details |
|-------|---------|
| **ID** | BUG-009 |
| **Module** | Search |
| **Severity** | 🟡 Medium |
| **Priority** | P3 |
| **Status** | ✅ Fixed |

**Description:**  
Clicking page 2 in search results reloads page 1.

---

### BUG-010: Mobile Menu Overlap Issue
| Field | Details |
|-------|---------|
| **ID** | BUG-010 |
| **Module** | UI |
| **Severity** | 🟡 Medium |
| **Priority** | P3 |
| **Status** | ✅ Fixed |

**Description:**  
On mobile devices, hamburger menu overlaps with search bar.

---

### BUG-011: Date Format Inconsistency
| Field | Details |
|-------|---------|
| **ID** | BUG-011 |
| **Module** | Order History |
| **Severity** | 🟡 Medium |
| **Priority** | P3 |
| **Status** | ✅ Fixed |

**Description:**  
Different date formats used across the application (DD/MM/YYYY vs MM-DD-YYYY).

---

### BUG-012: Filter Not Cleared After Category Change
| Field | Details |
|-------|---------|
| **ID** | BUG-012 |
| **Module** | Product Catalog |
| **Severity** | 🟡 Medium |
| **Priority** | P3 |
| **Status** | 🔄 Open |

**Description:**  
Price filters remain applied when switching between categories.

---

## Low Priority Bugs 🟢

### BUG-013: Typo in Error Message
| Field | Details |
|-------|---------|
| **ID** | BUG-013 |
| **Module** | Login |
| **Severity** | 🟢 Low |
| **Priority** | P4 |
| **Status** | ✅ Fixed |

**Description:**  
Error says "Pasword" instead of "Password".

---

### BUG-014: Footer Links Not Underlined on Hover
| Field | Details |
|-------|---------|
| **ID** | BUG-014 |
| **Module** | UI |
| **Severity** | 🟢 Low |
| **Priority** | P4 |
| **Status** | ✅ Fixed |

---

### BUG-015: Console Errors on Homepage
| Field | Details |
|-------|---------|
| **ID** | BUG-015 |
| **Module** | General |
| **Severity** | 🟢 Low |
| **Priority** | P4 |
| **Status** | ⏸️ Deferred |

**Description:**  
Minor JavaScript warnings in browser console (non-breaking).

---

## Bug Trend Analysis

```
Week 1: ████████████ 12 bugs found
Week 2: ████████ 8 bugs found  
Week 3: ████ 4 bugs found (regression)
Week 4: █ 1 bug found
```

---

## Key Metrics

| Metric | Value |
|--------|-------|
| Total Bugs Found | 15 |
| Critical/High | 7 (47%) |
| Bug Detection Rate | 0.6 bugs/hour |
| Average Fix Time | 2.3 days |
| Reopen Rate | 6.7% |

---
*Bug Reports documented by Sabesh R R*
