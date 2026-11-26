OrangeHrm
OrangeHRM System Users – Playwright Automation



📌 Project Overview




This project focuses on automating the System Users module of the OrangeHRM application using Playwright with JavaScript.

It covers user management, search functionality, filtering, and form validations through end-to-end Application URL:
OrangeHRM Demo – System Users

🛠️ Tech Stack

Playwright
JavaScript
Node.js
Playwright Test
Chromium
Git & GitHub

📂 Project Structure

OrangeHRM-Playwright/
│
├── tests/
│   └── admin/
│       └── systemusers.spec.js
│
├── playwright.config.js
├── package.json
├── package-lock.json
└── README.md

✅ Test Scenarios

System Users

Verify System Users page navigation.
Validate page elements and buttons.
Search & Filter

Search users by username.
Search by employee name.
Filter by user role and status.
Verify search results and no-record scenarios.
User Management

Add new users.
Edit existing users.
Delete users.
Validate mandatory fields and dropdown selections.
Negative Testing

Validate empty mandatory fields.
Verify invalid form submissions.
Validate error messages and input handling.

⚙️ Prerequisites

Node.js
npm
Visual Studio Code
Git

🚀 Installation

1. Clone the repository

git clone <YOUR_GITHUB_REPOSITORY_URL>
2. Navigate to the project

cd OrangeHRM-Playwright
3. Install dependencies

npm install
4. Install Playwright browsers

npx playwright install

▶️ Run Tests

Run all test cases:

npx playwright test
Run tests in headed mode:

npx playwright test --headed
Run a specific test file:

npx playwright test tests/admin/systemusers.spec.js
Run tests in debug mode:

npx playwright test --debug

📊 Test Reports

Generate and view the HTML report:

npx playwright show-report
The report provides test execution status, passed and failed cases, execution time, and failure details.

AUTHOR

Varun Dharmavaram 




📌 Disclaimer

This project is created for learning and automation testing practice using the OrangeHRM demo application. It is not officially affiliated with OrangeHRM.



