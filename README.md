# Java Selenium JUnit Cucumber Test Automation Framework

## 📋 Project Overview

This is a **Behavior-Driven Development (BDD)** test automation framework built with **Java**, **Selenium WebDriver**, **JUnit**, and **Cucumber**. The framework follows industry best practices and design patterns to provide a robust, scalable, and maintainable solution for web application testing.

## 🏗️ Project Structure

```
PROJECT/
├── src/
│   └── test/
│       └── java/
│           ├── common/                    # Common utilities and helpers
│           │   ├── BaseTest.java         # Base test class
│           │   ├── DriverManager.java    # WebDriver management
│           │   ├── ConfigReader.java     # Configuration reader
│           │   └── CommonUtils.java      # Utility methods
│           ├── features/                  # Cucumber feature files (.feature)
│           │   ├── login.feature
│           │   ├── checkout.feature
│           │   └── search.feature
│           ├── runner/                    # Test runner classes
│           │   └── TestRunner.java       # JUnit test runner
│           ├── stepdefinitions/          # Step definition classes
│           │   ├── LoginSteps.java
│           │   ├── CheckoutSteps.java
│           │   └── Hooks.java           # Before/After hooks
│           └── workflows/                # Page Objects & Business logic
│               ├── LoginPage.java
│               ├── HomePage.java
│               └── CheckoutPage.java
├── Configuration.xml                      # TestNG/JUnit configuration
├── ObjectRepository.json                  # Element locators repository
├── TestData.json                         # Test data repository
├── Dockerfile                            # Docker configuration
├── pom.xml                               # Maven dependencies
├── .classpath                            # Eclipse classpath
├── .project                              # Eclipse project file
└── .gitignore                            # Git ignore rules
```

## 🛠️ Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **Java** | 11+ | Programming Language |
| **Selenium WebDriver** | 4.x | Browser Automation |
| **JUnit** | 5.x | Test Framework |
| **Cucumber** | 7.x | BDD Framework |
| **Maven** | 3.6+ | Build & Dependency Management |
| **Docker** | Latest | Containerization |
| **WebDriverManager** | 5.x | Driver Management |

## ✨ Key Features

- ✅ **BDD Approach**: Gherkin-based feature files for business-readable scenarios
- ✅ **Page Object Model**: Maintainable page object design pattern
- ✅ **Data-Driven Testing**: Externalized test data in JSON format
- ✅ **Cross-Browser Testing**: Support for Chrome, Firefox, Edge, Safari
- ✅ **Parallel Execution**: Run tests in parallel for faster feedback
- ✅ **Docker Support**: Containerized test execution
- ✅ **Comprehensive Reporting**: HTML reports with screenshots
- ✅ **CI/CD Ready**: Jenkins, GitHub Actions integration
- ✅ **Object Repository**: Centralized element locator management
- ✅ **Automatic Driver Management**: WebDriverManager integration

## 📦 Prerequisites

Before running the tests, ensure you have:

- **Java JDK** 11 or higher
- **Maven** 3.6+
- **IDE**: IntelliJ IDEA, Eclipse, or VS Code
- **Git** (for version control)
- **Docker** (optional, for containerized execution)

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd project-name
```

### 2. Install Dependencies

```bash
mvn clean install
```

### 3. Update Configuration

Edit `TestData.json`:

```json
{
  "environment": {
    "baseUrl": "https://example.com",
    "browser": "chrome",
    "headless": false,
    "timeout": 30
  },
  "users": {
    "validUser": {
      "username": "testuser@example.com",
      "password": "Test@123"
    },
    "adminUser": {
      "username": "admin@example.com",
      "password": "Admin@123"
    }
  }
}
```

### 4. Update Object Repository

Edit `ObjectRepository.json`:

```json
{
  "LoginPage": {
    "usernameField": "//input[@id='username']",
    "passwordField": "//input[@id='password']",
    "loginButton": "//button[@id='login']",
    "errorMessage": "//div[@class='error']"
  },
  "HomePage": {
    "welcomeMessage": "//h1[@class='welcome']",
    "logoutButton": "//button[@id='logout']"
  }
}
```

## 🧪 Running Tests

### Run All Tests

```bash
mvn test
```

### Run Specific Feature

```bash
mvn test -Dcucumber.filter.tags="@login"
```

### Run with Specific Browser

```bash
mvn test -Dbrowser=chrome
mvn test -Dbrowser=firefox
mvn test -Dbrowser=edge
```

### Run in Headless Mode

```bash
mvn test -Dheadless=true
```

### Run with Tags

```bash
# Run smoke tests
mvn test -Dcucumber.filter.tags="@smoke"

# Run regression tests
mvn test -Dcucumber.filter.tags="@regression"

# Run specific scenarios
mvn test -Dcucumber.filter.tags="@smoke and @login"

# Exclude WIP tests
mvn test -Dcucumber.filter.tags="not @wip"
```

### Parallel Execution

```bash
mvn test -Dparallel=true -DthreadCount=4
```

### Run via TestRunner

```bash
mvn test -Dtest=TestRunner
```

## 📝 Writing Test Scenarios

### Example Feature File

Create `features/login.feature`:

```gherkin
Feature: User Login Functionality

  Background:
    Given user is on the login page

  @smoke @regression @login
  Scenario: Successful login with valid credentials
    When user enters username "testuser@example.com"
    And user enters password "Test@123"
    And user clicks on login button
    Then user should be redirected to home page
    And welcome message should be displayed

  @regression @login @negative
  Scenario: Login fails with invalid credentials
    When user enters username "invalid@example.com"
    And user enters password "WrongPass"
    And user clicks on login button
    Then error message "Invalid credentials" should be displayed
    And user should remain on login page

  @regression @login @negative
  Scenario Outline: Login with multiple invalid credentials
    When user enters username "<username>"
    And user enters password "<password>"
    And user clicks on login button
    Then error message "<error>" should be displayed

    Examples:
      | username              | password    | error                |
      | invalid@example.com   | Test@123    | Invalid username     |
      | testuser@example.com  | wrong       | Invalid password     |
      | @example.com          | Test@123    | Invalid email format |
```

### Example Step Definition

Create `stepdefinitions/LoginSteps.java`:

```java
package stepdefinitions;

import io.cucumber.java.en.*;
import org.junit.Assert;
import workflows.LoginPage;
import workflows.HomePage;

public class LoginSteps {
    
    private LoginPage loginPage;
    private HomePage homePage;
    
    public LoginSteps() {
        this.loginPage = new LoginPage();
        this.homePage = new HomePage();
    }
    
    @Given("user is on the login page")
    public void userIsOnLoginPage() {
        loginPage.navigateToLoginPage();
    }
    
    @When("user enters username {string}")
    public void userEntersUsername(String username) {
        loginPage.enterUsername(username);
    }
    
    @When("user enters password {string}")
    public void userEntersPassword(String password) {
        loginPage.enterPassword(password);
    }
    
    @When("user clicks on login button")
    public void userClicksLoginButton() {
        loginPage.clickLoginButton();
    }
    
    @Then("user should be redirected to home page")
    public void userShouldBeRedirectedToHomePage() {
        Assert.assertTrue("User not on home page", 
            homePage.isOnHomePage());
    }
    
    @Then("welcome message should be displayed")
    public void welcomeMessageShouldBeDisplayed() {
        Assert.assertTrue("Welcome message not displayed", 
            homePage.isWelcomeMessageDisplayed());
    }
    
    @Then("error message {string} should be displayed")
    public void errorMessageShouldBeDisplayed(String expectedError) {
        String actualError = loginPage.getErrorMessage();
        Assert.assertEquals("Error message mismatch", 
            expectedError, actualError);
    }
    
    @Then("user should remain on login page")
    public void userShouldRemainOnLoginPage() {
        Assert.assertTrue("Not on login page", 
            loginPage.isOnLoginPage());
    }
}
```

### Example Page Object

Create `workflows/LoginPage.java`:

```java
package workflows;

import common.BasePage;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.FindBy;
import org.openqa.selenium.support.PageFactory;

public class LoginPage extends BasePage {
    
    // Locators using @FindBy annotation
    @FindBy(id = "username")
    private WebElement usernameField;
    
    @FindBy(id = "password")
    private WebElement passwordField;
    
    @FindBy(id = "login")
    private WebElement loginButton;
    
    @FindBy(css = ".error-message")
    private WebElement errorMessage;
    
    // Constructor
    public LoginPage() {
        super();
        PageFactory.initElements(driver, this);
    }
    
    // Page methods
    public void navigateToLoginPage() {
        driver.get(getBaseUrl() + "/login");
        waitForPageLoad();
    }
    
    public void enterUsername(String username) {
        waitForElement(usernameField);
        usernameField.clear();
        usernameField.sendKeys(username);
    }
    
    public void enterPassword(String password) {
        waitForElement(passwordField);
        passwordField.clear();
        passwordField.sendKeys(password);
    }
    
    public void clickLoginButton() {
        waitForElement(loginButton);
        loginButton.click();
    }
    
    public String getErrorMessage() {
        waitForElement(errorMessage);
        return errorMessage.getText();
    }
    
    public boolean isOnLoginPage() {
        return driver.getCurrentUrl().contains("/login");
    }
    
    // Composite action
    public void login(String username, String password) {
        enterUsername(username);
        enterPassword(password);
        clickLoginButton();
    }
}
```

### Example Test Runner

Create `runner/TestRunner.java`:

```java
package runner;

import io.cucumber.junit.Cucumber;
import io.cucumber.junit.CucumberOptions;
import org.junit.runner.RunWith;

@RunWith(Cucumber.class)
@CucumberOptions(
    features = "src/test/java/features",
    glue = {"stepdefinitions", "common"},
    plugin = {
        "pretty",
        "html:target/cucumber-reports/cucumber.html",
        "json:target/cucumber-reports/cucumber.json",
        "junit:target/cucumber-reports/cucumber.xml"
    },
    monochrome = true,
    tags = "@regression",
    dryRun = false,
    publish = false
)
public class TestRunner {
    // This class will be empty - JUnit will use it to run Cucumber
}
```

### Example Hooks

Create `stepdefinitions/Hooks.java`:

```java
package stepdefinitions;

import io.cucumber.java.*;
import common.DriverManager;
import common.ScreenshotUtil;

public class Hooks {
    
    @Before
    public void beforeScenario(Scenario scenario) {
        System.out.println("Starting scenario: " + scenario.getName());
        DriverManager.initializeDriver();
    }
    
    @After
    public void afterScenario(Scenario scenario) {
        if (scenario.isFailed()) {
            byte[] screenshot = ScreenshotUtil.takeScreenshot();
            scenario.attach(screenshot, "image/png", scenario.getName());
        }
        DriverManager.quitDriver();
        System.out.println("Finished scenario: " + scenario.getName());
    }
    
    @BeforeStep
    public void beforeStep(Scenario scenario) {
        // Optional: Log before each step
    }
    
    @AfterStep
    public void afterStep(Scenario scenario) {
        // Optional: Take screenshot after each step
        if (scenario.isFailed()) {
            byte[] screenshot = ScreenshotUtil.takeScreenshot();
            scenario.attach(screenshot, "image/png", "Failed Step");
        }
    }
}
```

## 🐳 Docker Support

### Build Docker Image

```bash
docker build -t selenium-tests .
```

### Run Tests in Docker

```bash
docker run --rm selenium-tests
```

### Example Dockerfile

```dockerfile
FROM maven:3.8-openjdk-11

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
COPY Configuration.xml .
COPY ObjectRepository.json .
COPY TestData.json .

CMD ["mvn", "clean", "test"]
```

## 📊 Test Reports

After execution, reports are generated in:

```
target/
├── cucumber-reports/
│   ├── cucumber.html          # HTML report
│   ├── cucumber.json          # JSON report
│   └── cucumber.xml           # JUnit XML report
└── surefire-reports/
    └── TEST-*.xml             # Maven surefire reports
```

### View Reports

```bash
# Open HTML report
open target/cucumber-reports/cucumber.html

# Or on Windows
start target/cucumber-reports/cucumber.html
```

## 🎯 Framework Architecture

### Design Patterns

1. **Page Object Model (POM)**
   - Each page is a separate class
   - Encapsulates page elements and actions
   - Improves maintainability

2. **Singleton Pattern**
   - DriverManager ensures single WebDriver instance
   - ConfigReader loads configuration once

3. **Factory Pattern**
   - Browser factory for different browser types
   - Data factory for test data creation

4. **Facade Pattern**
   - Workflows combine multiple page actions
   - Simplifies complex operations

### Core Components

#### DriverManager
Manages WebDriver lifecycle:

```java
package common;

import io.github.bonigarcia.wdm.WebDriverManager;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.edge.EdgeDriver;

public class DriverManager {
    
    private static ThreadLocal<WebDriver> driver = new ThreadLocal<>();
    
    public static void initializeDriver() {
        String browser = ConfigReader.getBrowser();
        
        switch (browser.toLowerCase()) {
            case "chrome":
                WebDriverManager.chromedriver().setup();
                ChromeOptions chromeOptions = new ChromeOptions();
                if (ConfigReader.isHeadless()) {
                    chromeOptions.addArguments("--headless");
                }
                driver.set(new ChromeDriver(chromeOptions));
                break;
                
            case "firefox":
                WebDriverManager.firefoxdriver().setup();
                driver.set(new FirefoxDriver());
                break;
                
            case "edge":
                WebDriverManager.edgedriver().setup();
                driver.set(new EdgeDriver());
                break;
                
            default:
                throw new IllegalArgumentException("Browser not supported: " + browser);
        }
        
        driver.get().manage().window().maximize();
        driver.get().manage().timeouts().implicitlyWait(
            Duration.ofSeconds(ConfigReader.getTimeout())
        );
    }
    
    public static WebDriver getDriver() {
        return driver.get();
    }
    
    public static void quitDriver() {
        if (driver.get() != null) {
            driver.get().quit();
            driver.remove();
        }
    }
}
```

## 🔧 Configuration Management

### Configuration.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <environment>
        <baseUrl>https://example.com</baseUrl>
        <browser>chrome</browser>
        <headless>false</headless>
        <implicitWait>10</implicitWait>
        <explicitWait>30</explicitWait>
        <pageLoadTimeout>60</pageLoadTimeout>
    </environment>
    
    <reporting>
        <screenshotOnFailure>true</screenshotOnFailure>
        <reportDirectory>target/cucumber-reports</reportDirectory>
    </reporting>
    
    <execution>
        <parallel>false</parallel>
        <threadCount>1</threadCount>
    </execution>
</configuration>
```

## 🏷️ Tagging Strategy

Organize tests using tags:

```gherkin
@smoke          # Quick sanity tests (5-10 min)
@regression     # Full regression suite (30+ min)
@critical       # Business-critical tests
@wip            # Work in progress
@skip           # Temporarily disabled tests
@login          # Login-related tests
@checkout       # Checkout-related tests
@api            # API tests
@ui             # UI tests
@slow           # Long-running tests
```

## 🔄 CI/CD Integration

### Jenkins Pipeline

```groovy
pipeline {
    agent any
    
    tools {
        maven 'Maven 3.8'
        jdk 'JDK 11'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git '<repository-url>'
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn test -Dcucumber.filter.tags="@smoke"'
            }
        }
        
        stage('Report') {
            steps {
                cucumber reportTitle: 'Cucumber Report',
                         fileIncludePattern: '**/*.json',
                         jsonReportDirectory: 'target/cucumber-reports'
                
                publishHTML([
                    reportDir: 'target/cucumber-reports',
                    reportFiles: 'cucumber.html',
                    reportName: 'HTML Report'
                ])
            }
        }
    }
    
    post {
        always {
            junit 'target/cucumber-reports/*.xml'
        }
    }
}
```

### GitHub Actions

```yaml
name: Selenium Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 11
      uses: actions/setup-java@v3
      with:
        java-version: '11'
        distribution: 'temurin'
        cache: maven
    
    - name: Run tests
      run: mvn clean test
    
    - name: Generate Cucumber Report
      if: always()
      run: mvn verify
    
    - name: Upload Test Results
      if: always()
      uses: actions/upload-artifact@v3
      with:
        name: test-results
        path: |
          target/cucumber-reports/
          target/surefire-reports/
    
    - name: Publish Test Report
      if: always()
      uses: cucumber/cucumber-html-reporter@v1
      with:
        json-file: target/cucumber-reports/cucumber.json
```

## 📦 Maven Dependencies (pom.xml)

```xml
<dependencies>
    <!-- Selenium -->
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.15.0</version>
    </dependency>
    
    <!-- WebDriverManager -->
    <dependency>
        <groupId>io.github.bonigarcia</groupId>
        <artifactId>webdrivermanager</artifactId>
        <version>5.6.2</version>
    </dependency>
    
    <!-- Cucumber -->
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-java</artifactId>
        <version>7.14.0</version>
    </dependency>
    
    <dependency>
        <groupId>io.cucumber</groupId>
        <artifactId>cucumber-junit</artifactId>
        <version>7.14.0</version>
        <scope>test</scope>
    </dependency>
    
    <!-- JUnit -->
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.1</version>
        <scope>test</scope>
    </dependency>
    
    <!-- JSON Processing -->
    <dependency>
        <groupId>com.google.code.gson</groupId>
        <artifactId>gson</artifactId>
        <version>2.10.1</version>
    </dependency>
    
    <!-- Logging -->
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-simple</artifactId>
        <version>2.0.9</version>
    </dependency>
</dependencies>
```

## 🎨 Best Practices

1. **Naming Conventions**
   - Feature files: `feature_name.feature`
   - Step definitions: `FeatureNameSteps.java`
   - Page objects: `PageNamePage.java`
   - Use descriptive names

2. **Test Data Management**
   - Externalize test data
   - Use JSON/properties files
   - Never hardcode sensitive data

3. **Wait Strategies**
   - Prefer explicit waits over implicit
   - Avoid `Thread.sleep()`
   - Use WebDriverWait with expected conditions

4. **Error Handling**
   - Implement proper exception handling
   - Take screenshots on failure
   - Log meaningful error messages

5. **Code Reusability**
   - Use BasePage for common methods
   - Create utility classes
   - Follow DRY principle

6. **Version Control**
   - Commit meaningful changes
   - Use `.gitignore` appropriately
   - Keep feature branches

## 🐛 Troubleshooting

### Common Issues

**Issue**: WebDriver not found
```bash
# Solution: Use WebDriverManager
<dependency>
    <groupId>io.github.bonigarcia</groupId>
    <artifactId>webdrivermanager</artifactId>
</dependency>
```

**Issue**: Element not found
```java
// Solution: Use explicit waits
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("element")));
```

**Issue**: Tests fail in headless mode
```bash
# Solution: Check console for errors, run in headed mode for debugging
mvn test -Dheadless=false
```

## 📚 Resources

- **Selenium Documentation**: https://www.selenium.dev/documentation/
- **Cucumber Documentation**: https://cucumber.io/docs/cucumber/
- **JUnit 5 User Guide**: https://junit.org/junit5/docs/current/user-guide/
- **Maven Documentation**: https://maven.apache.org/guides/

## 📄 License

This project is licensed under the MIT License.

## 👥 Contributors

- **Your Name** - Initial work and maintenance

---

**Last Updated**: February 2026
**Framework Version**: 1.0.0
