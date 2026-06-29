# React GitHub Actions Demo

A simple React application built with **Vite** to demonstrate a **Continuous Integration (CI)** pipeline using **GitHub Actions**. This project focuses on automating the build process whenever code is pushed to the repository or a pull request is created.

---

## Project Overview

This project showcases how to:

* Build a React application using Vite
* Manage source code with Git and GitHub
* Automate the build process using GitHub Actions
* Validate code changes on every push and pull request

---

## Tech Stack

* React
* Vite
* JavaScript
* Git
* GitHub
* GitHub Actions

---

## Project Structure

```text
react-github-actions-demo/
│
├── .github/
│   └── workflows/
│       └── react-ci.yml
│
├── public/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── assets/
│
├── package.json
├── vite.config.js
├── index.html
└── README.md
```

---

## Getting Started

### Prerequisites

Make sure the following software is installed:

* Node.js (v20 or later)
* npm
* Git
* Visual Studio Code (Recommended)

Verify the installation:

```bash
node -v
npm -v
git --version
```

---

## Clone the Repository

```bash
git clone https://github.com/<your-username>/react-github-actions-demo.git
```

Navigate to the project directory:

```bash
cd react-github-actions-demo
```

---

## Install Dependencies

```bash
npm install
```

---

## Run the Development Server

```bash
npm run dev
```

Open your browser and visit:

```
http://localhost:5173
```

---

## Build the Application

Create a production build:

```bash
npm run build
```

The production files will be generated inside the `dist` directory.

---

## Preview the Production Build

```bash
npm run preview
```

---

# GitHub Actions CI Pipeline

The project includes a GitHub Actions workflow located at:

```text
.github/workflows/react-ci.yml
```

The workflow is triggered when:

* Code is pushed to the `main` branch
* A Pull Request is opened against the `main` branch

### Workflow Steps

1. Checkout the repository
2. Set up Node.js
3. Install project dependencies
4. Build the React application
5. Report the workflow status

---

## Sample Workflow

```yaml
name: React CI Pipeline

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm install

      - run: npm run build
```

---

## Git Workflow

Create a new feature:

```bash
git checkout -b feature/new-feature
```

Stage changes:

```bash
git add .
```

Commit:

```bash
git commit -m "Add new feature"
```

Push:

```bash
git push origin feature/new-feature
```

Create a Pull Request on GitHub.

---

## Available Scripts

| Command           | Description                  |
| ----------------- | ---------------------------- |
| `npm install`     | Install project dependencies |
| `npm run dev`     | Start development server     |
| `npm run build`   | Build the application        |
| `npm run preview` | Preview production build     |

---

## CI Pipeline Flow

```text
Developer
    │
    ▼
Push Code to GitHub
    │
    ▼
GitHub Actions Triggered
    │
    ▼
Checkout Repository
    │
    ▼
Setup Node.js
    │
    ▼
Install Dependencies
    │
    ▼
Build Application
    │
    ▼
Workflow Success
```

---

## Future Enhancements

* Add ESLint validation
* Add unit testing with Vitest
* Add reusable GitHub Actions workflows
* Add code coverage reports
* Add security scanning
* Add deployment to AWS or another cloud platform

---

## Learning Objectives

Through this project you will learn:

* Building React applications with Vite
* Git version control
* GitHub repository management
* GitHub Actions fundamentals
* Continuous Integration (CI)
* YAML workflow configuration
* Automated build validation

---

## Author

**Rohan Gambhir**

Aspiring DevOps Engineer | AWS | Docker | Kubernetes | GitHub Actions | Terraform

---

## License

This project is licensed under the MIT License.
