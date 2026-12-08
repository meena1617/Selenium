# Day 16 – TestNG Framework with Selenium

## Overview

Learned the basics of the TestNG testing framework and practiced executing Java test cases using different TestNG annotations and execution methods. Also explored how TestNG can be integrated with Selenium WebDriver for browser automation.

## Topics Practiced

### 1. TestNG Basics
- Introduction to TestNG.
- Creating and executing test cases.
- Understanding the `@Test` annotation.
- Running test cases using TestNG.

### 2. TestNG Annotations
- `@BeforeSuite`
- `@AfterSuite`
- `@BeforeTest`
- `@AfterTest`
- `@BeforeClass`
- `@AfterClass`
- `@BeforeMethod`
- `@AfterMethod`
- `@Test`

### 3. Test Execution Control
- Default execution order.
- Setting execution priority using `priority`.
- Disabling test cases using `enabled = false`.
- Ignoring test methods and classes.
- Understanding test execution flow.

### 4. Selenium with TestNG
- Initializing the browser before test execution.
- Executing Selenium test methods.
- Using lifecycle annotations for browser setup and cleanup.
- Closing the browser after test execution.

## Practical Examples

- Created basic TestNG test cases.
- Practiced different lifecycle annotations.
- Checked the default execution order.
- Controlled test execution using priorities.
- Executed and skipped selected test methods.
- Practiced class-level and method-level Ignore functionality.
- Integrated TestNG with Selenium WebDriver.

## Technologies Used

- Java 17
- Selenium WebDriver
- TestNG
- Maven
- Chrome Browser
- Eclipse IDE

## How to Run

**Prerequisites:**
- Java 17
- Maven
- Google Chrome

Run the following command from the project directory:

```bash
mvn test
```

Browser-based examples require an internet connection and valid website locators. Edge and Firefox are needed only for the optional cross-browser suite.

## Important Notes

- Priority examples demonstrate execution order using simulated actions.
- XML nesting was corrected in the adapted classroom examples.
- Browser cleanup was improved.
- Examples have not been live-tested.

## Learning Outcome

Understood how TestNG manages test execution using annotations, priorities and execution controls. Also learned how to manage Selenium browser operations through TestNG lifecycle methods.
