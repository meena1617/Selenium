# Day 15 – POM with Product and Cart Management

## About This Practice

Today, I extended my basic Page Object Model knowledge by creating a Selenium automation project for an online shopping website. I automated the complete shopping flow, starting from login to product selection, cart management and logout.

## Project Structure

```text
src
└── test
    └── java
        ├── base
        │   └── BaseTest.java
        ├── pages
        │   ├── LoginPage.java
        │   ├── ProductsPage.java
        │   └── CartPage.java
        └── tests
            ├── LoginTest.java
            ├── ProductsTest.java
            ├── CartTest.java
            └── TestRunner.java
```

## What I Practiced

**1. Browser Setup**
- Initialized WebDriver in BaseTest.
- Used inheritance to share the driver instance.
- Managed browser setup and cleanup.

**2. Login Automation**
- Implemented valid and invalid login scenarios.
- Created reusable login methods.
- Verified login results.

**3. Product Management**
- Retrieved product names and prices.
- Sorted products using dropdown options.
- Selected products by their names.
- Added selected products to the shopping cart.

**4. Cart Management**
- Checked cart item count.
- Verified selected products in the cart.
- Removed products from the cart.
- Practiced continue shopping functionality.

**5. Test Execution**
- Separated page classes and test classes.
- Used assertions to validate expected results.
- Managed test execution through a central TestRunner class.
- Handled browser cleanup safely.

## Selenium Concepts Learned

- Page Object Model (POM)
- Encapsulation and Inheritance
- Constructors
- WebDriver sharing
- Reusable methods
- `@FindBy` and PageFactory
- Dynamic XPath
- List of WebElements
- Select class for dropdowns
- Assertions and exception handling

## Test Cases Executed

| Test Case | Description |
|---|---|
| TC01 | Login with valid credentials |
| TC02 | Login with invalid credentials |
| TC03 | Display product details |
| TC04 | Sort products by price |
| TC05 | Add a selected product to cart |
| TC06 | Verify cart badge count |
| TC07 | Check cart product details |
| TC08 | Remove a product from cart |
| TC09 | Continue shopping |
| TC10 | Logout from the application |

## Tools & Technologies

- Java
- Selenium WebDriver
- Maven
- Chrome Browser
- Eclipse IDE
- Git & GitHub

## Practice Application

[SauceDemo – Shopping Website](https://www.saucedemo.com/)

## Key Takeaway

Learned how to organize a real-time shopping automation project using POM. Practiced creating reusable page methods, managing products and validating shopping cart operations using Selenium WebDriver and Java.
