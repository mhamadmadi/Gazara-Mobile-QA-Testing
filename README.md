# Gazara Mobile — Manual QA Testing Project
Overview

A self-directed manual testing project simulating a real pre-development QA workflow. This project covers the Gazara mobile app — a conceptual grocery shopping platform — tested against wireframe designs using Jira and Zephyr Scale.

# Scope note: 
This project covers mobile only. No live application exists; testing was performed against Canva wireframes to simulate requirements and design review before development.

# What This Project Demonstrates
Requirement analysis from UI wireframes and documentation
Writing user stories with Gherkin-style (Given/When/Then) acceptance criteria
Designing test cases using risk-based coverage (deep validation testing on high-complexity flows, lighter coverage on simple navigation screens)
Executing a full test cycle in a real test management tool (Zephyr Scale)
Building requirement-to-test traceability
Identifying and documenting requirements/design gaps through structured review

# Project Files
| File | Description |
user-stories-acceptance-criteria.md	15 user stories with Given/When/Then acceptance criteria
Test cases.xlsx	39 test cases exported directly from Zephyr Scale
Zephyr - Jira (Execution Summary).pdf	Full test execution results and pass/blocked breakdown by story
Zephyr - Jira (Traceability Report).pdf	Requirement-to-test-case traceability matrix with execution results
Gazara Grocery Store (Mobile part 1).png
Gazara Grocery Store (Mobile part 2).png

# Process
1) Requirement analysis — reviewed Canva wireframes and documentation
2) User stories & acceptance criteria — written in Jira, Given/When/Then format
3) Test case design — 39 test cases authored in Zephyr Scale, linked to their originating user stories, using a risk-based approach (deep coverage on Login/Signup/Cart/Checkout, lighter coverage on navigation-only screens)
4) Execution — full test cycle run against the wireframes
5) Reporting — execution summary and traceability reports generated natively from Zephyr

# Tools Used: 
Jira · Zephyr Scale · Gherkin/BDD · Risk-based Manual Testing

# About
This project was built to practice and demonstrate a complete manual QA workflow — from requirement analysis through test design, execution, and reporting — and is part of an ongoing journey into software testing and QA, with automation and API testing next on the roadmap.
