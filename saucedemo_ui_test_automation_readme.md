# SauceDemo UI Test Automation Framework

An end-to-end UI test automation framework for the **Swag Labs (SauceDemo)** e-commerce web application, built using **Java 17**, **Selenium WebDriver 4**, **TestNG 7**, and **Maven** following the **Page Object Model (POM)** design pattern.

> **Digital Egypt Pioneers Initiative (DEPI)** — *Track: Software Testing*

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Application Under Test (AUT)](#-application-under-test-aut)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Test Coverage & Design](#-test-coverage--design)
- [Framework Quality & Best Practices](#-framework-quality--best-practices)
- [Execution Results](#-execution-results)
- [Problems Found & Fixed](#-problems-found--fixed)
- [How to Run](#-how-to-run)
- [Team & Contributors](#-team--contributors)

---

## 🔍 Overview

This automated test suite validates the complete user purchase journey on **SauceDemo**—from authentication and product browsing to cart management and checkout confirmation—automatically on every execution.

- **16 Automated Test Cases** spanning **5 core modules**.
- **Page Object Model (POM)** for clean separation of concerns and high maintainability.
- **100% Pass Rate (16/16 passing)** verified across **5 consecutive full runs**.

---

## 🌐 Application Under Test (AUT)

**SauceDemo (Swag Labs)** is a demo e-commerce web application designed by Sauce Labs for practicing UI test automation. It features a complete e-commerce flow and multiple built-in user personas ideal for both positive and negative testing:

**User Flow:**
`Login` $\rightarrow$ `Products` $\rightarrow$ `Cart` $\rightarrow$ `Checkout` $\rightarrow$ `Confirmation`

**Built-in Test Users:**
- `standard_user` (Valid end-to-end purchase flow)
- `locked_out_user` (Negative login validation)
- `problem_user`
- `performance_glitch_user`

---

## 🛠 Tech Stack

| Technology | Version / Role |
| :--- | :--- |
| **Java** | `17` — Core programming language |
| **Selenium WebDriver** | `4` — Browser automation (includes Selenium Manager for automatic driver management) |
| **TestNG** | `7` — Test runner, assertions, suite configurations, and `@DataProvider` |
| **Maven** | Build automation, dependency management, and Surefire reporting |
| **Git & GitHub** | Version control and repository hosting |

---

## 🏗 Architecture

The framework implements a strict 3-layer **Page Object Model (POM)** architecture:

```text
┌───────────────────────────┐
│       Test Classes        │  ──▶ What to check (Test logic & Assertions)
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│       Page Objects        │  ──▶ Screen-specific Locators & User Actions
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│    Selenium WebDriver     │  ──▶ Real Chrome browser interaction
└───────────────────────────┘
```

* **Zero Locator Leakage:** Test classes never interact with raw locators directly. If a UI element changes on the website, only the corresponding Page Object class requires updating.

---

## 📁 Project Structure

```text
saucedemo-automation/
├── pom.xml                  # Maven dependencies and build configuration
├── testng.xml               # Full regression suite profile (all 16 test cases)
├── testng-smoke.xml         # Smoke suite profile (high-priority subset)
├── docs/                    # Project documentation and Traceability Matrix
└── src/
    ├── main/java/.../pages/ # Page Object classes (one class per screen)
    │   ├── BasePage.java
    │   ├── LoginPage.java
    │   ├── CartPage.java
    │   ├── CheckoutPage.java
    │   └── ...
    └── test/java/.../
        ├── base/            # Shared browser setup and centralized data
        │   ├── BaseTest.java
        │   └── TestData.java
        └── tests/           # TestNG test classes (one class per module)
            ├── LoginTest.java
            ├── CartTest.java
            └── ...
```

---

## 🧪 Test Coverage & Design

### Module Breakdown (16 Total Cases)

| Module | Total Cases | Positive | Negative |
| :--- | :---: | :---: | :---: |
| **Authentication** | 5 | 1 | 4 |
| **Inventory** | 3 | 3 | — |
| **Product Detail** | 1 | 1 | — |
| **Cart** | 2 | 2 | — |
| **Checkout** | 4 | 3 | 1 |
| **Navigation** | 1 | 1 | — |
| **Total** | **16** | **11** | **5** |

### Prioritization & Tagging
Every test case is categorized by type and priority (`7 High`, `8 Medium`, `1 Low`), enabling fast smoke execution on critical user paths before running the full regression suite.

### Data-Driven Testing (`@DataProvider`)
All four negative authentication scenarios (`wrong password`, `empty username`, `empty password`, and `locked-out user`) share identical test steps and are powered by a single TestNG `@DataProvider` method (`invalidLogins()`), eliminating code duplication.

---

## ✨ Framework Quality & Best Practices

- **Explicit Waits Only:** Synchronizes strictly with real application signals (element visibility, button states, URL transitions)—zero `Thread.sleep()` calls.
- **Test Independence:** Each test method launches and terminates a fresh browser session via `BaseTest`, preventing state leakage across tests.
- **Centralized Test Data:** Credentials, product details, and checkout information are maintained in a single source of truth (`TestData`).
- **Full Traceability:** Every manual Test Case ID maps directly to a named automation method documented in an Excel Traceability Matrix.

---

## 📊 Execution Results

- **Pass Rate:** `16 / 16` passing (`0` failures, `0` skips)
- **Stability:** Verified across `5` consecutive green full-suite runs
- **Full Suite Execution Time:** `~30 seconds`
- **Smoke Suite Runs:** `13` validated executions

---

## 🐛 Problems Found & Fixed

1. **Environment Bug — Arabic-Digit Port Issue:**
   - **Symptom:** Windows regional settings caused Selenium to construct a non-ASCII port argument (`--port=٩٦٠٥`), causing ChromeDriver to crash immediately on startup.
   - **Root Cause:** Locale-dependent number formatting in the JVM environment.
   - **Fix:** Pinned the format locale explicitly to Latin digits.

2. **Flaky Test — Cart Rendering Race Condition:**
   - **Symptom:** A cart verification test passed during smoke runs (`0.359s`) but failed intermittently during full-suite runs on the exact same codebase.
   - **Root Cause:** A timing race condition where the assertion executed before the cart page finished rendering.
   - **Fix:** Replaced timing assumptions with explicit waits tied to application signals (button state, URL, and element presence). As a side effect, overall suite execution became **~2× faster**.

---

## 🚀 How to Run

### Prerequisites
- **Java JDK 17** installed and configured in `PATH`
- **Apache Maven** installed and configured in `PATH`
- **Google Chrome** browser installed

### Execution Commands

1. **Run the full test suite (all 16 tests):**
   ```bash
   mvn test
   ```

2. **Run the priority smoke subset:**
   ```bash
   mvn test -DsuiteXmlFile=testng-smoke.xml
   ```

3. **Run in headless mode (without opening a visible browser window):**
   ```bash
   mvn test -Dheadless=true
   ```

### Test Reports
After execution, TestNG and Maven Surefire reports are automatically generated under:
```text
target/surefire-reports/
```

---

## 👥 Team & Contributors

- **Saad Khamis** — [LinkedIn](https://www.linkedin.com/in/saad-khamis) | [GitHub Repo](https://github.com/saad-khamis/saucedemo-automation)
- **Youssef Oada** — [LinkedIn](https://www.linkedin.com/in/youssef-oada)
- **Mohmed Metwally** — [GitHub](https://github.com/mohmedmetwlly-a11y/Final-Project)
- **Ahmed Mohamed**
- **Mohamed Kamal (Mohmed Eissa)** — [LinkedIn](https://www.linkedin.com/in/mohmed-eissa)