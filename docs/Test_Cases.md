# 🧪 Test Cases - E-Commerce Website Testing

## Module 1: User Registration

### TC_REG_001: Valid User Registration
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Precondition** | User is on registration page |
| **Steps** | 1. Enter valid name<br>2. Enter valid email<br>3. Enter valid password<br>4. Confirm password<br>5. Click Register |
| **Expected Result** | User registered successfully, redirected to login |
| **Status** | ✅ Pass |

### TC_REG_002: Registration with Existing Email
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Precondition** | Email already exists in system |
| **Steps** | 1. Enter existing email<br>2. Fill other fields<br>3. Click Register |
| **Expected Result** | Error: "Email already exists" |
| **Status** | ✅ Pass |

### TC_REG_003: Registration with Invalid Email Format
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Enter invalid email (no @)<br>2. Click Register |
| **Expected Result** | Validation error displayed |
| **Status** | ✅ Pass |

### TC_REG_004: Password Mismatch
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Enter password<br>2. Enter different confirm password<br>3. Click Register |
| **Expected Result** | Error: "Passwords do not match" |
| **Status** | ✅ Pass |

### TC_REG_005: Empty Required Fields
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Leave all fields empty<br>2. Click Register |
| **Expected Result** | All required field errors displayed |
| **Status** | ✅ Pass |

---

## Module 2: User Login

### TC_LOG_001: Valid Login
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Precondition** | User is registered |
| **Steps** | 1. Enter valid email<br>2. Enter valid password<br>3. Click Login |
| **Expected Result** | User logged in, redirected to homepage |
| **Status** | ✅ Pass |

### TC_LOG_002: Invalid Password
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Enter valid email<br>2. Enter wrong password<br>3. Click Login |
| **Expected Result** | Error: "Invalid credentials" |
| **Status** | ✅ Pass |

### TC_LOG_003: Non-Existent User
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Enter unregistered email<br>2. Click Login |
| **Expected Result** | Error: "User not found" |
| **Status** | ✅ Pass |

### TC_LOG_004: Remember Me Functionality
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Login with Remember Me checked<br>2. Close browser<br>3. Reopen application |
| **Expected Result** | User remains logged in |
| **Status** | ✅ Pass |

### TC_LOG_005: Logout Functionality
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Precondition** | User is logged in |
| **Steps** | 1. Click Logout button |
| **Expected Result** | User logged out, session cleared |
| **Status** | ✅ Pass |

---

## Module 3: Product Search

### TC_SRC_001: Search by Product Name
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Enter product name in search<br>2. Press Enter |
| **Expected Result** | Relevant products displayed |
| **Status** | ✅ Pass |

### TC_SRC_002: Search with No Results
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Enter non-existent product<br>2. Press Enter |
| **Expected Result** | "No products found" message |
| **Status** | ✅ Pass |

### TC_SRC_003: Search with Special Characters
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Enter special characters<br>2. Press Enter |
| **Expected Result** | Handled gracefully, no errors |
| **Status** | ⚠️ Bug Found |

### TC_SRC_004: Filter by Category
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Select category filter<br>2. Apply filter |
| **Expected Result** | Only category products shown |
| **Status** | ✅ Pass |

### TC_SRC_005: Sort by Price
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Select "Price: Low to High"<br>2. View results |
| **Expected Result** | Products sorted by ascending price |
| **Status** | ✅ Pass |

---

## Module 4: Shopping Cart

### TC_CART_001: Add Product to Cart
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Go to product page<br>2. Click "Add to Cart" |
| **Expected Result** | Product added, cart count updated |
| **Status** | ✅ Pass |

### TC_CART_002: Update Product Quantity
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Precondition** | Product in cart |
| **Steps** | 1. Change quantity to 3<br>2. Click Update |
| **Expected Result** | Quantity and total updated |
| **Status** | ✅ Pass |

### TC_CART_003: Remove Product from Cart
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Click Remove button |
| **Expected Result** | Product removed, total recalculated |
| **Status** | ✅ Pass |

### TC_CART_004: Cart Persistence
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Add item to cart<br>2. Logout<br>3. Login again |
| **Expected Result** | Cart items retained |
| **Status** | ⚠️ Bug Found |

### TC_CART_005: Apply Discount Code
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Enter valid coupon<br>2. Click Apply |
| **Expected Result** | Discount applied to total |
| **Status** | ✅ Pass |

---

## Module 5: Checkout

### TC_CHK_001: Complete Checkout Flow
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Precondition** | Items in cart, user logged in |
| **Steps** | 1. Click Checkout<br>2. Enter shipping address<br>3. Select payment method<br>4. Confirm order |
| **Expected Result** | Order placed successfully |
| **Status** | ✅ Pass |

### TC_CHK_002: Add New Shipping Address
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Click "Add New Address"<br>2. Fill all fields<br>3. Save |
| **Expected Result** | Address saved and selectable |
| **Status** | ✅ Pass |

### TC_CHK_003: Invalid Card Details
| Field | Details |
|-------|---------|
| **Priority** | High |
| **Steps** | 1. Enter invalid card number<br>2. Submit |
| **Expected Result** | Error: "Invalid card details" |
| **Status** | ✅ Pass |

### TC_CHK_004: Order Confirmation Email
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Complete order<br>2. Check email |
| **Expected Result** | Confirmation email received |
| **Status** | ⚠️ Bug Found |

### TC_CHK_005: Empty Cart Checkout
| Field | Details |
|-------|---------|
| **Priority** | Medium |
| **Steps** | 1. Go to checkout with empty cart |
| **Expected Result** | Message: "Cart is empty" |
| **Status** | ✅ Pass |

---

## Test Summary

| Module | Total TC | Passed | Failed |
|--------|----------|--------|--------|
| Registration | 5 | 5 | 0 |
| Login | 5 | 5 | 0 |
| Search | 5 | 4 | 1 |
| Cart | 5 | 4 | 1 |
| Checkout | 5 | 4 | 1 |
| **Total** | **25** | **22** | **3** |

> **Note**: Additional 25+ test cases for User Profile, Admin Panel, and edge cases are documented in the detailed Excel sheet.

---
*Test Cases prepared by Sabesh R R*
