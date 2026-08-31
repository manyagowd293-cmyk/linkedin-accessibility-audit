# LinkedIn Accessibility Audit & Architecture

Audited Site: linkedin.com/login
Tools: Lighthouse, Keyboard-only Tab test

## 1. Project Boundaries
This is a monorepo:
- /client : Frontend - React. Shows UI. Must be accessible.
- /server : Backend - Node.js. Gives data.
- /docs : All audit proof and screenshots.
- /test : Testing - Checks accessibility automatically.

## 2. Local Setup - How to run
git clone your-repo-link
cd client -> npm install -> npm run dev
cd server -> npm install -> npm run dev

## 3. Architecture Tree
linkedin-accessibility-audit/
├── client/
├── server/
├── docs/
│   └── client/ (screenshots)
├── test/
├── accessibility-audit.csv
└── README.md

## 4. First Vertical Slice
Feature: Accessible Login Form
Client has proper label, focus ring, contrast -> Server checks login -> Test checks with keyboard only.

## 5. Audit Result
Found 5 issues. Full details in docs/audit-report.md and accessibility-audit.csv
Lighthouse score: 88/100
