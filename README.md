# Node.js CI/CD Demo

A small Express REST API with Jest tests and a GitHub Actions CI workflow.

## Requirements

- Node.js 22 or later
- npm
- Git

## Run locally

```bash
npm install
npm start
```

Open:
- http://localhost:3000/
- http://localhost:3000/health

## Run tests

```bash
npm test
```

## Push to GitHub

1. Create an empty GitHub repository named `nodejs-ci-demo`.
2. Open a terminal in this project directory.
3. Run:

```bash
git init
git add .
git commit -m "Initial Node.js application"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/nodejs-ci-demo.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## GitHub Actions

The workflow is located at `.github/workflows/ci-cd.yml`.
It runs on pushes and pull requests targeting `main`, installs dependencies,
and executes the Jest test suite.

This starter configures continuous integration (CI). It does not deploy the
application to a hosting provider. A hosting platform and deployment settings
are needed for continuous deployment (CD).
