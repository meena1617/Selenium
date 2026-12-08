# Day 14 – Page Object Model (POM) in Selenium

## Topics Covered

### 1. Introduction to POM
- Understanding Page Object Model.
- Why POM is used in Selenium.
- Advantages of using POM.
- Separating test code from page code.

### 2. Page Class
- Creating a separate Java class for each web page.
- Locating web elements using `@FindBy`.
- Initializing elements using `PageFactory.initElements()`.
- Creating methods for page actions.

### 3. Test Class
- Creating separate test classes.
- Creating objects for page classes.
- Calling page methods from test classes.
- Writing test cases for web applications.

### 4. Important Annotations and Methods
- `@FindBy`
- `PageFactory.initElements()`
- `@Test`
- `@BeforeMethod`
- `@AfterMethod`

## Project Structure

```text
POMProject
│
├── src/test/java
│   │
│   ├── pages
│   │   └── LoginPage.java
│   │
│   └── tests
│       └── LoginTest.java
│
└── pom.xml
```

## Practice

- Created a LoginPage class.
- Located username, password and login button elements.
- Created methods for entering username and password.
- Created a LoginTest class.
- Called LoginPage methods from the test class.
- Automated the login functionality using POM.

## Key Learning

Understood how to implement the Page Object Model in Selenium by separating page elements and actions from test cases.

POM makes automation code easier to maintain, reuse and organize.
