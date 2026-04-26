<div align="center">
  <img src="https://playwright.dev/img/playwright-logo.svg" alt="Playwright Logo" width="120" />

  <h1>🚀 Playwright Test Automation Project</h1>
  
  <p>
    <strong>A robust, scalable, and modern automated testing suite using Playwright.</strong>
  </p>

  <p>
    <a href="https://playwright.dev/"><img src="https://img.shields.io/badge/Playwright-v1.x-2EAD33?style=for-the-badge&logo=playwright" alt="Playwright"></a>
    <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js-%3E%3D%2016-339933?style=for-the-badge&logo=node.js" alt="Node.js"></a>
    <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"></a>
    <a href="https://github.com/colinhacks/zod"><img src="https://img.shields.io/badge/Zod-Schema_Validation-3068b7?style=for-the-badge&logo=zod" alt="Zod"></a>
  </p>
</div>

---

## ✨ Overview

Welcome to the **Playwright Test Automation Project**. This repository is designed to showcase an enterprise-grade testing architecture encompassing both **API** and **UI** automation. It emphasizes code reusability, strict schema validation, robust fixtures, and organized project structure.

## 🏗️ Project Architecture

We follow a domain-driven approach to organize our tests for maximum maintainability:

```text
pw2505/
├── 📁 tests/
│   ├── 🛫 flight/        # End-to-end flight booking scenarios
│   ├── 🏨 booker/        # RESTful Booker API testing (auth, CRUD)
│   ├── 🌐 heroku/        # Comprehensive UI interaction tests (The Internet)
│   └── 📝 todos/         # TodoMVC application tests & visual snapshots
├── 📁 playwright-report/ # Generated test execution reports
├── 📁 test-results/      # Test artifacts (traces, videos, screenshots)
├── ⚙️ playwright.config.ts
└── 📦 package.json
```

## 🧪 Test Coverage

Our suite covers a diverse range of testing layers and domains:

- **API Testing (`/booker`)**: Complete validation of the Restful-Booker API. Verifies authentication, bookings, updates, and implements `zod` for response schema validation.
- **UI Components (`/heroku`)**: Mastery of web elements. Covers advanced UI interactions including Drag & Drop, File Uploads/Downloads, Hover events, iFrames, and Alerts.
- **End-to-End Scenarios (`/flight`)**: Comprehensive flow testing simulating a complete user journey for booking flights.
- **Visual Regression (`/todos`)**: Utilizes Playwright's visual comparison tools to ensure pixel-perfect rendering of the TodoMVC application.

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v16.x or higher)
- `npm` or `yarn`

### 🛠️ Installation

1. **Clone the repository:**
   ```bash
   git clone <repo-url>
   cd pw2505
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Install Playwright Browsers:**
   ```bash
   npx playwright install --with-deps
   ```

## 🎮 Running Tests

Execute the test suite using our standardized npm scripts or directly via Playwright CLI.

**Run the complete suite (Headless Mode):**
```bash
npx playwright test
```

**Run in UI Mode (Interactive Debugging):**
```bash
npx playwright test --ui
```

**Run tests in Headed Mode:**
```bash
npx playwright test --headed
```

**Run a specific test directory:**
```bash
npx playwright test tests/heroku/
```

## 📊 Reporting

Playwright generates detailed HTML reports natively. To view the report from your last run:

```bash
npx playwright show-report
```

*The report includes detailed execution traces, network logs, and screenshots on failure.*

## 🤝 Contributing

We welcome contributions! To maintain a pristine repository, please:
1. Ensure all tests pass locally (`npx playwright test`).
2. Run linters and formatting checks.
3. Submit a Pull Request detailing your changes and their impact.

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.
