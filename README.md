# AutomationExercise Web Automation Framework

---

## 📌 Overview

This project is a **Playwright + Pytest based Web UI Automation Framework** designed to validate the complete **user lifecycle** of a SaaS-style web application using the public demo site:

**Application Under Test:**  
https://automationexercise.com  

The framework automates a real-world business flow:

Register → Login → User Verification → User Actions → Logout → Session Validation


This mirrors how **enterprise web portals, admin dashboards, and customer platforms** are tested in production environments.

---

## 🧰 Tech Stack

- Python  
- Pytest  
- Playwright  
- Pytest-HTML Reporting  
- Page Object Model (POM)  

---

## ✅ What Is Automated

| Area                     | Coverage |
|--------------------------|----------|
| User Registration        | Yes |
| Login & Authentication   | Yes |
| Session Handling         | Yes |
| User Validation          | Yes |
| User Navigation          | Yes |
| Logout & Session Cleanup | Yes |
| UI Validation            | Yes |

---

## 🏗 Framework Architecture

| Component | Purpose |
|---------|---------|
| `pages/` | Page Object Model (UI interaction layer) |
| `tests/` | Test execution layer |
| `data/` | Test data |
| `reports/` | HTML execution reports |
| `traces/` | Playwright trace files |
| `requirements.txt` | Python dependencies |
| `pytest.ini` | Pytest configuration |
| `README.md` | Project documentation |

---

## 🧠 Design Principles

This framework follows **enterprise automation best practices**:

- Page Object Model to isolate UI locators from test logic  
- Pytest fixtures to manage browser lifecycle  
- Data-driven execution using external test data  
- Automatic screenshot and HTML reporting  
- CI-ready test execution  

---

## ⚙️ Setup

### Install Dependencies

```bash
pip install -r requirements.txt
playwright install

---
Run Tests
pytest
---
Reports

After execution, a self-contained HTML report is generated at:
reports/report.html

The report includes:

Test status

Execution time

Failure screenshots
