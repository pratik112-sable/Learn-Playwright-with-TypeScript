# 🎭 Playwright Automation Testing – Complete Notes & Interview Questions

## 📌 Introduction to Playwright

### What is Playwright?

Playwright is an **open-source browser automation framework developed by Microsoft**. It is used for automating web browsers and performing end-to-end (E2E) testing of web applications.

It also provides APIs for testing web services and backend APIs.

- Developed by Microsoft.
- First released in 2020.
- Open-source Node.js library.
- Supports multiple browsers and programming languages.
- Mainly used for end-to-end testing and browser automation.

### What is Node.js?

Node.js is an open-source, cross-platform JavaScript runtime environment that allows developers to execute JavaScript code outside a web browser.

---

## 🚀 Features of Playwright

### 1. Cross-Browser Testing
Playwright supports three major browser engines:

- Chromium – Google Chrome, Microsoft Edge.
- Firefox – Mozilla Firefox.
- WebKit – Browser engine used by Safari.

### 2. Cross-Platform Support
Playwright runs on:
- Windows
- macOS
- Linux

### 3. Cross-Language Support
Playwright supports multiple programming languages:

- JavaScript
- TypeScript
- Java
- Python
- C#

### 4. Mobile Web Testing
Playwright supports mobile browser emulation, including:
- Chrome on Android device profiles.
- Safari on iPhone device profiles.

It can emulate mobile screen sizes, touch events, user agents, and device characteristics. It is not a replacement for testing on every real mobile device.

### 5. API Testing
Playwright provides a built-in API testing feature that allows testers to:
- Send GET, POST, PUT, PATCH, and DELETE requests.
- Validate API responses.
- Verify response status codes.
- Test backend services.
- Combine API and UI testing.

### 6. Automatic Waiting (Auto-Waiting)
Playwright automatically waits for elements to become actionable before performing operations.

For example, it checks whether an element is:
- Visible
- Stable
- Enabled
- Receiving events

This reduces flaky test cases.

### 7. Handles Complex Elements
Playwright supports:
- Shadow DOM
- Iframes
- Dynamic elements
- Nested elements
- Modern web components

### 8. Parallel Execution
Playwright supports parallel test execution, allowing multiple test cases to run simultaneously and reducing execution time.

### 9. Built-in Reporters
Playwright provides different reporting formats:

- HTML
- JSON
- JUnit
- Line
- List
- Dot

It also supports third-party reporting tools such as Allure.

---

## 🛠️ Important Playwright Tools

### 1. Playwright Inspector

Playwright Inspector is a debugging tool that helps developers debug test scripts.

Features:
- Inspect locators.
- View action execution.
- Debug test cases step by step.
- Verify locators in real time.

### 2. Codegen (Code Generator)

Codegen records user interactions with a browser and automatically generates Playwright test scripts.

Example:

```bash
npx playwright codegen https://www.google.com
```

Benefits:
- Generates locators automatically.
- Creates test scripts based on user actions.
- Helps beginners learn Playwright syntax.

### 3. Trace Viewer

Trace Viewer is a debugging tool that helps investigate test failures.

It captures:
- Screenshots
- DOM snapshots
- Network activity
- Console logs
- Test execution steps
- Action details

Example:

```bash
npx playwright show-trace trace.zip
```

---

# 📘 JavaScript vs TypeScript

## What is JavaScript?

JavaScript is a dynamically typed programming language.

This means we do not need to specify the data type explicitly when declaring variables.

Example:

```javascript
let age = 30;
let name = "John";

age = "Thirty"; // Allowed
```

JavaScript allows a variable to hold values of different types during execution.

## What is TypeScript?

TypeScript is a statically typed superset of JavaScript developed by Microsoft.

It supports type definitions and catches many type-related errors during development and compilation.

Example:

```typescript
let age: number = 30;
let name: string = "John";

age = "Thirty"; // TypeScript compilation error
```

### Difference Between JavaScript and TypeScript

| JavaScript | TypeScript |
|---|---|
| Dynamically typed | Supports static type checking |
| Does not require type annotations | Supports type annotations |
| Errors may appear at runtime | Many type errors are caught during development |
| Runs directly in browsers and Node.js | Compiles/transpiles into JavaScript |
| Less strict about variable types | Provides stronger type safety |

---

# 📖 Why TypeScript?

### What is ECMAScript?

ECMAScript (ES) is the language specification that defines the standards for JavaScript.

JavaScript implementations follow the ECMAScript standard.

Some important versions include:

- ES3
- ES5
- ES6 (ES2015)
- ES2016 and later versions

### What is TypeScript?

TypeScript is a superset of JavaScript.

It includes all standard JavaScript features along with additional features such as:

- Static typing
- Interfaces
- Enums
- Generics
- Type annotations
- Access modifiers

TypeScript code is compiled into JavaScript, which can run in browsers and Node.js.

### Why do we use TypeScript?

1. **Static Type Checking:** Helps identify type-related errors during development.
2. **Better Code Quality:** Makes code easier to maintain.
3. **Improved Readability:** Types make code easier to understand.
4. **Better IDE Support:** Provides autocomplete and intelligent suggestions.
5. **Easy Maintenance:** Useful for large-scale automation frameworks.
6. **Object-Oriented Programming:** Supports classes, interfaces, inheritance, and other OOP concepts.

---

# ⚙️ Playwright Installation and Setup

### Step 1: Install Node.js

Download and install Node.js:

https://nodejs.org/

Verify installation:

```bash
node -v
npm -v
```

### Step 2: Create a Project

```bash
mkdir PlaywrightAutomation
cd PlaywrightAutomation
```

### Step 3: Install Playwright

```bash
npm init playwright@latest
```

Select TypeScript or JavaScript during setup.

### Step 4: Run Test Cases

```bash
npx playwright test
```

### Step 5: Run Tests in UI Mode

```bash
npx playwright test --ui
```

### Step 6: Open HTML Report

```bash
npx playwright show-report
```

---

# 🎯 Playwright Interview Questions and Answers

## Basic-Level Questions

### 1. What is Playwright?

Playwright is an open-source automation framework developed by Microsoft for automating web browsers and performing end-to-end testing.

### 2. What are the browsers supported by Playwright?

Playwright supports:
- Chromium
- Firefox
- WebKit

### 3. What are the programming languages supported by Playwright?

JavaScript, TypeScript, Java, Python, and C#.

### 4. What is Node.js?

Node.js is a JavaScript runtime environment that allows JavaScript code to execute outside the browser.

### 5. What is the difference between Selenium and Playwright?

| Selenium | Playwright |
|---|---|
| Supports multiple browsers | Supports Chromium, Firefox, WebKit |
| Supports multiple languages | Supports multiple languages |
| Uses WebDriver-based automation | Uses browser automation protocols |
| Explicit waits are commonly used | Provides built-in auto-waiting |
| Supports distributed execution through Grid | Supports parallel execution through its test runner |
| Supports many browser environments | Provides built-in browser contexts |

### 6. What is Auto-Waiting in Playwright?

Auto-waiting is a feature that automatically waits until an element is ready for an action before executing it.

### 7. What is Playwright Inspector?

It is a debugging tool that helps inspect locators and execute test steps interactively.

### 8. What is Codegen in Playwright?

Codegen records browser interactions and automatically generates Playwright test scripts.

### 9. What is Trace Viewer?

Trace Viewer is a debugging tool that provides screenshots, DOM snapshots, network requests, and execution details to investigate test failures.

### 10. What is a Playwright Reporter?

A reporter generates test execution results in different formats, such as HTML, JSON, and JUnit.

---

## Intermediate-Level Questions

### 11. What is the difference between Browser, Browser Context, and Page?

- **Browser:** Represents a browser instance.
- **Browser Context:** Provides an isolated browser session.
- **Page:** Represents an individual browser tab or window.

### 12. What is a Locator in Playwright?

A locator is used to find and interact with web elements.

Example:

```typescript
const username = page.locator("#username");

await username.fill("admin");
```

### 13. What are the different types of locators in Playwright?

Some commonly used locators are:

```typescript
page.getByRole()
page.getByText()
page.getByLabel()
page.getByPlaceholder()
page.getByTestId()
page.locator()
```

### 14. What is the difference between Locator and ElementHandle?

- Locator represents a way to find an element and resolves it when an action is performed.
- ElementHandle represents a specific DOM element instance.

Locators are generally recommended because they support auto-waiting and retryability.

### 15. What is the difference between `page.locator()` and `page.getByRole()`?

`page.locator()` uses CSS, XPath, or other supported selectors.

`page.getByRole()` identifies elements based on their accessible role and optionally their accessible name.

Example:

```typescript
await page.getByRole("button", {
  name: "Login"
}).click();
```

### 16. What is the difference between `waitForTimeout()` and Auto-Waiting?

- Auto-Waiting waits for an element to become actionable.
- `waitForTimeout()` waits for a fixed duration.

Auto-waiting and condition-based waits are preferred over fixed delays.

### 17. What is a Browser Context?

A Browser Context is an isolated browser session that allows multiple users to be tested independently without sharing cookies or cache.

### 18. How do you handle dropdowns in Playwright?

For a standard HTML select dropdown:

```typescript
await page.locator("#country").selectOption("India");
```

For a custom dropdown:

```typescript
await page.getByRole("combobox").click();
await page.getByText("India").click();
```

### 19. How do you handle alerts in Playwright?

```typescript
page.on("dialog", async dialog => {
  console.log(dialog.message());
  await dialog.accept();
});
```

### 20. How do you handle frames in Playwright?

```typescript
const frame = page.frameLocator("#frame");

await frame.locator("#username").fill("admin");
```

---

## Advanced-Level Questions

### 21. What is the difference between `beforeEach()` and `beforeAll()`?

- `beforeEach()` executes before every test.
- `beforeAll()` executes once before all tests in a test group or file, depending on its scope.

### 22. What is Parallel Execution in Playwright?

Parallel execution allows multiple test cases to run simultaneously using different workers.

Example:

```bash
npx playwright test --workers=4
```

### 23. What is API Testing in Playwright?

Playwright provides `APIRequestContext` to send HTTP requests and validate API responses.

Example:

```typescript
import { test, expect } from "@playwright/test";

test("Get API response", async ({ request }) => {
  const response = await request.get(
    "https://jsonplaceholder.typicode.com/posts/1"
  );

  expect(response.status()).toBe(200);
});
```

### 24. What is the Page Object Model (POM)?

Page Object Model is a design pattern used in automation frameworks.

It separates page locators and page actions from test scripts.

Benefits:
- Code reusability.
- Easy maintenance.
- Better readability.
- Reduced code duplication.

### 25. How do you capture a screenshot in Playwright?

```typescript
await page.screenshot({
  path: "screenshot.png"
});
```

### 26. How do you execute a specific test file?

```bash
npx playwright test tests/login.spec.ts
```

### 27. How do you execute tests in headed mode?

```bash
npx playwright test --headed
```

### 28. How do you execute tests in debug mode?

```bash
npx playwright test --debug
```

### 29. How do you retry failed test cases?

Configure retries in `playwright.config.ts`:

```typescript
export default defineConfig({
  retries: 2
});
```

### 30. What is the difference between JavaScript and TypeScript?

JavaScript is dynamically typed, whereas TypeScript provides static type checking through type annotations and compiler checks.

---

# 📂 Suggested GitHub Repository Structure

```text
Playwright-Automation/
│
├── README.md
│
├── tests/
│   ├── login.spec.ts
│   └── homepage.spec.ts
│
├── pages/
│   └── LoginPage.ts
│
├── test-data/
│   └── testData.json
│
├── playwright.config.ts
│
├── package.json
│
└── .gitignore
```

---

# 📚 Useful Learning Resources

1. [Official Playwright Documentation](https://playwright.dev/)
2. [Playwright Installation Guide](https://playwright.dev/docs/intro)
3. [Playwright Locators](https://playwright.dev/docs/locators)
4. [Playwright API Testing](https://playwright.dev/docs/api-testing)
5. [Playwright Test Reporters](https://playwright.dev/docs/test-reporters)
6. [TypeScript Official Documentation](https://www.typescriptlang.org/docs/)

---

# 🎯 Learning Roadmap

- [ ] Introduction to Playwright
- [ ] JavaScript Fundamentals
- [ ] TypeScript Fundamentals
- [ ] Playwright Installation
- [ ] Locators and Selectors
- [ ] Browser, Context, and Page
- [ ] Handling Web Elements
- [ ] Auto-Waiting and Assertions
- [ ] Handling Dropdowns, Alerts, and Frames
- [ ] Mouse and Keyboard Actions
- [ ] Handling Windows and Tabs
- [ ] API Testing
- [ ] Page Object Model (POM)
- [ ] Fixtures and Hooks
- [ ] Parallel Execution
- [ ] Screenshot and Video
- [ ] Trace Viewer and Debugging
- [ ] HTML Reporting
- [ ] GitHub Integration
- [ ] CI/CD Integration

---

**Happy Learning! 🚀**

If you find this repository useful, don't forget to ⭐ Star the repository.

