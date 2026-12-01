# ShopperStack – Manual Testing Test Cases
## 1. Login Module
| TC ID | Test Scenario | Test Steps | Expected Result |
|---|---|---|---|
| TC_001 | Login with valid credentials | Enter valid username and password, click Login | User should log in successfully |
| TC_002 | Login with invalid password | Enter valid username and invalid password | Error message should be displayed |
| TC_003 | Login with blank fields | Leave username and password blank, click Login | Validation message should be displayed |
| TC_004 | Password masking | Enter password in password field | Password should be masked |

## 2. Registration Module
| TC ID | Test Scenario | Test Steps | Expected Result |
|---|---|---|---|
| TC_005 | Register with valid details | Enter all valid details and click Register | Account should be created |
| TC_006 | Register with existing email | Enter an already registered email | Appropriate error message should appear |
| TC_007 | Register with invalid email | Enter an invalid email format | Validation message should appear |
| TC_008 | Register with blank fields | Leave mandatory fields empty | Required field messages should appear |

## 3. Product Module
| TC ID | Test Scenario | Test Steps | Expected Result |
|---|---|---|---|
| TC_009 | Search for a product | Enter product name in search box | Relevant products should be displayed |
| TC_010 | Search unavailable product | Enter a product that does not exist | No products found message should appear |
| TC_011 | View product details | Select a product | Correct product details should be displayed |
| TC_012 | Add product to cart | Click Add to Cart | Product should be added to cart |


## 5. Checkout and Payment Module

| TC ID | Test Scenario | Test Steps | Expected Result |
|---|---|---|---|
| TC_017 | Proceed to checkout | Click Checkout from cart | Checkout page should open |
| TC_018 | Enter valid address | Enter valid delivery details | Address should be accepted |
| TC_019 | Complete successful payment | Select payment method and complete payment | Payment should be successful |
| TC_020 | Verify order confirmation | Complete successful payment | Order confirmation should be displayed |

## 6. Admin Module

| TC ID | Test Scenario | Test Steps | Expected Result |
|---|---|---|---|
| TC_021 | Admin login | Enter valid admin credentials | Admin dashboard should open |
| TC_022 | Accept merchant product | Select pending product and click Accept | Product should be approved |
| TC_023 | Delete product | Select product and click Delete | Product should be deleted |

## 7. Merchant Module

| TC ID | Test Scenario | Test Steps | Expected Result |
|---|---|---|---|
| TC_024 | Merchant login | Enter valid merchant credentials | Merchant dashboard should open |
| TC_025 | Add new product | Enter product details and click Add | Product should be added |
| TC_026 | Update product | Edit product details and save | Updated details should be displayed |
| TC_027 | Delete product | Select product and click Delete | Product should be deleted |

## Testing Notes
- Test Case Design: Positive and Negative Testing
- Testing Type: Functional Testing
- Testing Method: Manual Testing
- Defect Tracking Tool: Jira
