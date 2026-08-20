# Playwright E2E Testing Framework (JavaScript)

End-to-end test automation framework using **Playwright** with **Cucumber BDD** for an ecommerce application.

## Tech Stack

- **Playwright** — Browser automation and assertions
- **Cucumber.js** — BDD-style test execution with Gherkin feature files
- **Node.js** — Runtime environment (CommonJS modules)
- **GitHub Actions** — CI/CD pipeline

## Project Structure

```
playwright-e2e-js/
├── .github/workflows/
│   └── playwright.yml          # CI pipeline config
├── features/
│   ├── ecommerce1.feature      # Gherkin BDD scenarios
│   └── step_definitions/
│       └── steps.js            # Cucumber step implementations
├── pageobjects/
│   ├── POManager.js            # Page Object Manager (factory)
│   ├── LoginPage.js            # Login page actions & locators
│   ├── DashboardPage.js        # Product listing page
│   ├── CartPage.js             # Cart & checkout page
│   └── OrderSummaryPage.js     # Order confirmation & history
├── tests/
│   └── clientPOManager.spec.js # Playwright test spec (non-BDD)
├── utils/
│   └── testdata.json           # Test data (credentials, products)
├── .gitignore
├── package.json
└── playwright.config.js
```

## Setup Commands

Commands used to initialize and set up this project:

| # | Command | Description |
|---|---------|-------------|
| 1 | `npm init -y` | Initialize Node.js project with default `package.json` |
| 2 | `npm install --save-dev @playwright/test` | Install Playwright Test framework |
| 3 | `npm install --save-dev @cucumber/cucumber` | Install Cucumber.js for BDD support |
| 4 | `npx playwright install` | Download browser binaries (Chromium, Firefox, WebKit) |

## Running Tests

### Cucumber BDD Tests

```bash
npx cucumber-js
```

Runs the Gherkin feature files located in `features/` with step definitions from `features/step_definitions/`.

**Sample output:**
```
1) Product : ADIDAS ORIGINAL => Price : $ 11500
 Product Added To Cart
... | 6a868cd821054ba465e32b2b |

1 scenario (1 passed)
6 steps (6 passed)
```

### Playwright Spec Tests

```bash
npx playwright test
```

Runs tests from the `tests/` directory across Chromium, Firefox, and WebKit.

### Useful Flags

```bash
npx cucumber-js --exit          # Force exit after tests complete
npx playwright test --headed    # Run with visible browser
npx playwright test --project=chromium  # Run on specific browser
npx playwright show-report      # Open HTML report
```

## Page Object Model

The framework uses the **Page Object Model (POM)** design pattern with a `POManager` class that acts as a factory for all page objects:

- **LoginPage** — Handles navigation to the app and user authentication
- **DashboardPage** — Searches for products and adds them to cart
- **CartPage** — Navigates to cart, fills checkout details, places order
- **OrderSummaryPage** — Verifies order confirmation and order history

## Test Scenario

The main test flow covers:

1. Login to the ecommerce application
2. Search for a product and add it to cart
3. Verify product appears in the cart
4. Enter shipping details (country selection) and place the order
5. Verify order appears in the order history

**Application Under Test:** https://rahulshettyacademy.com/client

## CI/CD

GitHub Actions workflow (`.github/workflows/playwright.yml`) runs Playwright tests on every push/PR to `main`/`master`:

- Installs dependencies with `npm ci`
- Downloads Playwright browsers
- Runs tests on Ubuntu
- Uploads HTML report as artifact (retained 30 days)

## Configuration

**playwright.config.js** highlights:
- Test directory: `./tests`
- Parallel execution enabled
- HTML reporter
- Trace collection on first retry
- Browsers: Chromium, Firefox, WebKit
- CI-specific: 2 retries, single worker, `test.only` forbidden
