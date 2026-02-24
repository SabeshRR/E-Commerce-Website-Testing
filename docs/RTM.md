# 📊 Requirements Traceability Matrix (RTM)

## Document Information

| Field | Details |
|-------|---------|
| **Project** | E-Commerce Website Testing |
| **Prepared By** | Sabesh R R |
| **Date** | February 2026 |

---

## RTM Overview

The Requirements Traceability Matrix establishes the relationship between:
- **Business Requirements (BR)**
- **Functional Requirements (FR)**
- **Test Cases (TC)**
- **Defects (BUG)**

---

## User Registration Module

| Req ID | Requirement | Test Case ID | Status | Defects |
|--------|-------------|--------------|--------|---------|
| BR-001 | User can create account | TC_REG_001 | ✅ Covered | - |
| FR-001.1 | Validate unique email | TC_REG_002 | ✅ Covered | - |
| FR-001.2 | Email format validation | TC_REG_003 | ✅ Covered | - |
| FR-001.3 | Password confirmation | TC_REG_004 | ✅ Covered | - |
| FR-001.4 | Required field validation | TC_REG_005 | ✅ Covered | - |
| FR-001.5 | Password strength indicator | TC_REG_006 | ✅ Covered | BUG-008 |

---

## User Login Module

| Req ID | Requirement | Test Case ID | Status | Defects |
|--------|-------------|--------------|--------|---------|
| BR-002 | User can login | TC_LOG_001 | ✅ Covered | - |
| FR-002.1 | Invalid credentials error | TC_LOG_002, TC_LOG_003 | ✅ Covered | BUG-013 |
| FR-002.2 | Remember me functionality | TC_LOG_004 | ✅ Covered | - |
| FR-002.3 | Secure logout | TC_LOG_005 | ✅ Covered | - |
| FR-002.4 | Session management | TC_LOG_006 | ✅ Covered | - |

---

## Product Search Module

| Req ID | Requirement | Test Case ID | Status | Defects |
|--------|-------------|--------------|--------|---------|
| BR-003 | Search products | TC_SRC_001 | ✅ Covered | - |
| FR-003.1 | No results handling | TC_SRC_002 | ✅ Covered | - |
| FR-003.2 | Special char handling | TC_SRC_003 | ✅ Covered | BUG-002 |
| FR-003.3 | Category filter | TC_SRC_004 | ✅ Covered | BUG-012 |
| FR-003.4 | Price sorting | TC_SRC_005 | ✅ Covered | - |
| FR-003.5 | Search pagination | TC_SRC_006 | ✅ Covered | BUG-009 |

---

## Shopping Cart Module

| Req ID | Requirement | Test Case ID | Status | Defects |
|--------|-------------|--------------|--------|---------|
| BR-004 | Manage cart items | TC_CART_001-005 | ✅ Covered | - |
| FR-004.1 | Add to cart | TC_CART_001 | ✅ Covered | - |
| FR-004.2 | Update quantity | TC_CART_002 | ✅ Covered | - |
| FR-004.3 | Remove items | TC_CART_003 | ✅ Covered | - |
| FR-004.4 | Cart persistence | TC_CART_004 | ✅ Covered | BUG-003 |
| FR-004.5 | Apply discount | TC_CART_005 | ✅ Covered | BUG-004 |

---

## Checkout Module

| Req ID | Requirement | Test Case ID | Status | Defects |
|--------|-------------|--------------|--------|---------|
| BR-005 | Complete purchase | TC_CHK_001 | ✅ Covered | - |
| FR-005.1 | Shipping address | TC_CHK_002 | ✅ Covered | - |
| FR-005.2 | Payment validation | TC_CHK_003 | ✅ Covered | BUG-001 |
| FR-005.3 | Order confirmation | TC_CHK_004 | ✅ Covered | BUG-006 |
| FR-005.4 | Empty cart check | TC_CHK_005 | ✅ Covered | BUG-005 |

---

## Coverage Summary

| Module | Requirements | Test Cases | Coverage |
|--------|-------------|------------|----------|
| Registration | 6 | 6 | 100% |
| Login | 5 | 6 | 100% |
| Search | 6 | 6 | 100% |
| Cart | 5 | 5 | 100% |
| Checkout | 5 | 5 | 100% |
| User Profile | 4 | 5 | 100% |
| Admin Panel | 6 | 8 | 100% |
| **Total** | **37** | **41** | **100%** |

---

## Traceability Graph

```
Requirements (37)
      │
      ▼
Test Cases (50+)
      │
      ▼
Defects (15)
      │
      ▼
Test Results
```

---

## Key Insights

✅ **100% Forward Traceability** - All requirements mapped to test cases  
✅ **100% Backward Traceability** - All test cases linked to requirements  
✅ **Defect Mapping** - All bugs linked to failing test cases  
✅ **No Orphan Test Cases** - Every test case validates a requirement

---
*RTM prepared by Sabesh R R*
